#!/usr/bin/env python3
"""Collect food prices from Open Prices (Open Food Facts) and write prices.json.

Uses only the Python standard library. Run locally:  COUNTRY=DE python3 scripts/update_prices.py
Prices are country-wide medians across all stores, NOT Penny-specific.
Items with too few usable samples are skipped (or keep their previous value).
Read the log output to see which category tags worked and adjust TARGETS below.
"""
import datetime, json, os, statistics, sys, time
import urllib.error, urllib.parse, urllib.request

API = "https://prices.openfoodfacts.org/api/v1/prices"
COUNTRY = os.environ.get("COUNTRY", "DE").upper()
CURRENCY = os.environ.get("CURRENCY", "EUR").upper()
DAYS = int(os.environ.get("DAYS", "120"))          # only prices newer than this
MIN_SAMPLES = int(os.environ.get("MIN_SAMPLES", "3"))
MAX_PAGES = 2
OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), "..", "prices.json")
UA = "BudgetMealPlanner/1.0 (github.com personal project)"

# id (must match DEFAULT_ITEMS in index.html) -> how to look it up.
#   tags: candidate Open Food Facts category tags, tried in order
#   lo/hi: plausible range in EUR per kg (or per litre); values outside are dropped as errors
#   pack: grams/ml per piece for items the site counts in pieces (cans)
# Items NOT listed (eggs, tortillas, pita, lemon, bread, ...) stay manual.
TARGETS = {
    "rice":      dict(tags=["en:rices", "en:rice"], lo=0.8, hi=7),
    "pasta":     dict(tags=["en:pastas", "en:dry-pastas"], lo=0.8, hi=6),
    "noodles":   dict(tags=["en:noodles", "en:instant-noodles"], lo=1, hi=10),
    "bulgur":    dict(tags=["en:bulgur", "en:couscous"], lo=1, hi=8),
    "potatoes":  dict(tags=["en:potatoes"], lo=0.5, hi=5),
    "oats":      dict(tags=["en:rolled-oats", "en:oat-flakes", "en:oats"], lo=0.8, hi=7),
    "lentils":   dict(tags=["en:lentils", "en:dried-lentils"], lo=1.5, hi=9),
    "flour":     dict(tags=["en:wheat-flours", "en:flours"], lo=0.4, hi=4),
    "onions":    dict(tags=["en:onions"], lo=0.5, hi=5),
    "carrots":   dict(tags=["en:carrots"], lo=0.5, hi=5),
    "cabbage":   dict(tags=["en:cabbages", "en:white-cabbages"], lo=0.4, hi=5),
    "peppers":   dict(tags=["en:bell-peppers", "en:peppers"], lo=1.5, hi=9),
    "zucchini":  dict(tags=["en:zucchini", "en:courgettes"], lo=1, hi=7),
    "eggplant":  dict(tags=["en:eggplants", "en:aubergines"], lo=1, hi=8),
    "cucumber":  dict(tags=["en:cucumbers"], lo=0.8, hi=6),
    "mushrooms": dict(tags=["en:mushrooms", "en:button-mushrooms"], lo=2, hi=12),
    "spinach":   dict(tags=["en:frozen-spinach", "en:spinach"], lo=1, hi=9),
    "frozenveg": dict(tags=["en:frozen-vegetables"], lo=1, hi=8),
    "bananas":   dict(tags=["en:bananas"], lo=0.8, hi=4),
    "chicken":   dict(tags=["en:chicken-breasts", "en:chicken-thighs", "en:chicken-meat"], lo=3, hi=20),
    "mince":     dict(tags=["en:minced-meats", "en:ground-beef", "en:minced-beef"], lo=4, hi=18),
    "fish":      dict(tags=["en:frozen-fish", "en:frozen-fish-fillets"], lo=4, hi=25),
    "tuna":      dict(tags=["en:canned-tuna", "en:tuna-in-oil"], lo=4, hi=25, pack=150),
    "tofu":      dict(tags=["en:tofu"], lo=3, hi=18),
    "feta":      dict(tags=["en:feta", "en:feta-cheese"], lo=4, hi=20),
    "cheese":    dict(tags=["en:cheeses", "en:grated-cheeses", "en:gouda"], lo=3, hi=25),
    "yogurt":    dict(tags=["en:plain-yogurts", "en:natural-yogurts", "en:yogurts"], lo=0.8, hi=8),
    "milk":      dict(tags=["en:milks", "en:uht-milks", "en:semi-skimmed-milks"], lo=0.5, hi=3),
    "oil":       dict(tags=["en:vegetable-oils", "en:sunflower-oils", "en:rapeseed-oils"], lo=1.5, hi=15),
    "soy":       dict(tags=["en:soy-sauces"], lo=2, hi=25),
    "coconut":   dict(tags=["en:coconut-milks"], lo=1.5, hi=9, pack=400),
    "tomatoes":  dict(tags=["en:canned-tomatoes", "en:chopped-tomatoes"], lo=0.8, hi=6, pack=400),
    "chickpeas": dict(tags=["en:canned-chickpeas", "en:chickpeas"], lo=0.8, hi=6, pack=400),
    "beans":     dict(tags=["en:canned-beans", "en:kidney-beans"], lo=0.8, hi=6, pack=400),
    "peanutbutter": dict(tags=["en:peanut-butters"], lo=2, hi=18),
}


def get(params):
    url = API + "?" + urllib.parse.urlencode(params)
    req = urllib.request.Request(url, headers={"User-Agent": UA, "Accept": "application/json"})
    with urllib.request.urlopen(req, timeout=30) as r:
        return json.load(r)


def per_kg(rec):
    """Return EUR per kg (or per litre) for one price record, or None if unusable."""
    try:
        price = rec.get("price")
        if price is None or rec.get("price_is_discounted"):
            return None
        per = (rec.get("price_per") or "").upper()
        if per == "KILOGRAM":
            return float(price)
        qty = (rec.get("product") or {}).get("product_quantity")
        if per in ("UNIT", "") and qty and float(qty) > 0:
            return float(price) / (float(qty) / 1000.0)
    except (TypeError, ValueError):
        pass
    return None


def samples_for_tag(tag, since):
    """Try two possible filter names (the API may support one or both)."""
    for key in ("category_tag", "product__categories_tags__contains"):
        values, status = [], "ok"
        for page in range(1, MAX_PAGES + 1):
            params = {key: tag, "currency": CURRENCY, "date__gte": since,
                      "location__osm_address_country_code": COUNTRY,
                      "order_by": "-date", "size": 100, "page": page}
            try:
                data = get(params)
            except urllib.error.HTTPError as e:
                status = f"HTTP {e.code}"
                break
            except Exception as e:  # network, JSON, timeout
                status = f"error {type(e).__name__}"
                break
            recs = data.get("items", [])
            values += [v for v in map(per_kg, recs) if v is not None]
            if page >= (data.get("pages") or 1):
                break
            time.sleep(0.5)
        print(f"    {key}={tag}: {len(values)} usable ({status})")
        if values:
            return values
    return []


def main():
    since = (datetime.date.today() - datetime.timedelta(days=DAYS)).isoformat()
    today = datetime.date.today().isoformat()
    try:
        with open(OUT, encoding="utf-8") as f:
            old = json.load(f).get("items", {})
    except Exception:
        old = {}
    items, fresh = dict(old), 0
    print(f"Country={COUNTRY} currency={CURRENCY} since={since}")
    for iid, cfg in TARGETS.items():
        print(f"- {iid}")
        for tag in cfg["tags"]:
            vals = [v for v in samples_for_tag(tag, since) if cfg["lo"] <= v <= cfg["hi"]]
            time.sleep(0.5)
            if len(vals) >= MIN_SAMPLES:
                m = statistics.median(vals)
                price = m * cfg["pack"] / 1000.0 if "pack" in cfg else m
                items[iid] = {"p": round(price, 2), "n": len(vals), "tag": tag, "date": today}
                fresh += 1
                print(f"    => {items[iid]['p']} EUR from {len(vals)} samples")
                break
        else:
            print("    => not enough data; keeping previous/manual value")
    out = {"updated": today, "country": COUNTRY, "currency": CURRENCY, "items": items}
    with open(OUT, "w", encoding="utf-8") as f:
        json.dump(out, f, indent=1, sort_keys=True)
    print(f"Updated {fresh} of {len(TARGETS)} items.")


if __name__ == "__main__":
    sys.exit(main())
