# Tamil Nadu Combined-Need Atlas (`realestate-tn`)

**Live Interactive Atlas:** [https://santhoshsathish94.github.io/realestate-tn/](https://santhoshsathish94.github.io/realestate-tn/)

A public-data spatial audit across **8,39,97,855 Tamil Nadu residents** (`82,025` Kontur `400m` H3 hexagons) identifying **non-metro Tamil Nadu towns in simultaneous need of both a secondary multi-specialty hospital and a modern K-12 school**.

## Public Datasets Cross-Checked
- **Kontur Population H3 (`400m` resolution):** `82,025` populated hexagons clipped strictly to Tamil Nadu's state boundary (`83,997,855` residents).
- **TN Health `CMCHIS` Empanelled Hospitals (`2,168`) & `NK-48` Golden-Hour Trauma Centers (`773`):** Official Government of Tamil Nadu multi-specialty surgical, maternal/NICU, and emergency trauma network.
- **Geofabrik OpenStreetMap Southern Zone PBF (`5,884` TN hospitals + border `JIPMER`/Puducherry/Kerala/Karnataka tertiary facilities):** Prevents Union-Territory enclave or state-border blind spots.
- **`CBSE SARAS` (`1,843` Tamil Nadu schools) + `UDISE+` (`57,566` schools across `428` blocks):** National-board Senior Secondary campuses cross-checked at both spatial (`8 km` / `12 km`) and raw-address levels.
- **`GeoNames` India Postal Directory (`11,875` TN localities / `2,035` PIN codes).**

## Strict Non-Metro & Ground-Truth Filters
1. **Excludes Top 12 Major Cities & Suburban Sprawl Rings (`20–52 km`):** `Chennai`, `Coimbatore`, `Madurai`, `Tiruchirappalli`, `Salem`, `Tiruppur`, `Erode`, `Vellore`, `Tirunelveli`, `Thoothukudi`, `Thanjavur`, `Nagercoil` (plus `Bengaluru/Hosur` and `Puducherry` urban cores).
2. **Excludes MBBS Medical College Catchments (`< 16 km`):** Filters out towns already adjacent to Government or Private Medical College teaching hospitals (including Tamil Nadu's 2022 Government Medical Colleges).
3. **Harmonic Combined-Need Score:** Ranks `553` official Towns, Municipalities, Taluk HQs, and Block HQs by simultaneous unmet hospital population (`15 km` catchment) and unmet K-12 child population (`8 km` catchment).

## Top 11 Verified Non-Metro Dual-Need Towns
1. **Komaralingam** (`Tiruppur` · `642204`) — Tier 1 (`3,56,042` in 15 km · `0` Pvt CMCHIS · `0` CBSE in 12 km)
2. **Kayathar** (`Thoothukudi` · `628952`) — Tier 1 (`3,11,152` in 15 km · `0` Pvt/Govt CMCHIS · `0` Trauma · `0` CBSE in 8 km)
3. **Sentharapatti** (`Salem` · `636110`) — Tier 1 (`2,13,060` in 15 km · `0` CMCHIS/Trauma · `46.6 km` to Med College · `0` CBSE in 12 km)
4. **Denkanikottai** (`Krishnagiri` · `635107`) — Tier 1 (`2,48,367` in 15 km · `0` Pvt CMCHIS · `0` CBSE in 12 km)
5. **Thathaiyangarpet** (`Tiruchirappalli` · `621214`) — Tier 1 (`2,97,047` in 15 km · `0` Pvt CMCHIS · `0` Trauma · `0` CBSE in 12 km)
6. **Vellakovil** (`Tiruppur` · `638111`) — Tier 1 (`2,14,047` in 15 km · `0` Pvt CMCHIS · `0` Trauma · `0` CBSE in 8 km)
7. **Kundadam** (`Tiruppur` · `638702`) — Tier 1 (`2,90,072` in 15 km · `0` Pvt CMCHIS · `0` Trauma · `0` CBSE in 12 km)
8. **Pernampattu** (`Vellore` · `635810`) — Tier 2 (`3,90,195` in 15 km · `1,02,207` in 5 km · `0` Pvt CMCHIS · `1` CBSE for `~24,370` kids)
9. **Uthangarai** (`Krishnagiri` · `635207`) — Tier 2 (`3,14,786` in 15 km · `0` Pvt CMCHIS · `1` CBSE for `~22,144` kids)
10. **Poompuhar / Kaveripoompattinam** (`Mayiladuthurai` · `609105`) — Tier 2 (`2,89,224` in 15 km · `0` Pvt CMCHIS · `1` CBSE for `~16,432` kids)
11. **Pennadam** (`Cuddalore` · `606105`) — Tier 2 (`2,99,930` in 15 km · `0` Pvt CMCHIS · `1` CBSE for `~18,658` kids)
