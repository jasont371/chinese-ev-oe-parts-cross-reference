# Chinese EV & Auto Parts OE Cross-Reference Dataset (2026)

Open-source OE part number cross-reference dataset, LHD vs. RHD fitment checklist, and EV diagnostic tool compatibility index maintained by **[Chinese Car Aftermarket](https://chinesecaraftermarket.com/)** (`sales@chinesecaraftermarket.com`).

> **Interactive Web Lookup (GitHub Pages):** https://jasont371.github.io/chinese-ev-oe-parts-cross-reference/  
> **Source Catalog (419+ Live Wholesale SKUs):** https://chinesecaraftermarket.com/wholesale/

## Dataset Coverage (Verified Real Export Stock — Updated 2026-12-31)

- **98 OE-Coded SKUs (119 Unique OE Part Numbers)** across:
  - **Geely Coolray (SX11 / Belgee X50 / Proton X50)** — 38 OE SKUs ([Full Guide](https://chinesecaraftermarket.com/guides/geely-coolray-oe-collision-and-service-parts-guide/) | [Русский каталог](https://chinesecaraftermarket.com/ru/geely-coolray-belgee-x50-zapchasti/))
  - **Haval Jolion (1.5T / HEV / Jolion Pro)** — 32 OE SKUs ([Full Guide](https://chinesecaraftermarket.com/guides/haval-jolion-oe-collision-and-service-parts-guide/) | [Русский каталог](https://chinesecaraftermarket.com/ru/haval-jolion-zapchasti/))
  - **BYD Seal EV** — 14 OE SKUs ([Collision & Wear Guide](https://chinesecaraftermarket.com/guides/byd-seal-collision-wear-and-aero-parts-guide/))
  - **BYD Atto 3 (Yuan Plus)** — 13 OE SKUs ([Collision & Maintenance Guide](https://chinesecaraftermarket.com/guides/byd-atto-3-collision-and-maintenance-parts-guide/))
  - **BYD Sealion 7 & BYD Shark 6** — ([Sealion 7 Guide](https://chinesecaraftermarket.com/guides/byd-sealion-7-body-lighting-and-wear-parts-guide/) | [Shark 6 4x4 Guide](https://chinesecaraftermarket.com/guides/byd-shark-6-4x4-upfit-and-fleet-parts-guide/))
- **15 EV & BYD Diagnostic Scanners & Battery Cell Balancers** ([2026 Compatibility Matrix](https://chinesecaraftermarket.com/guides/byd-ev-diagnostic-scanner-compatibility-matrix/))

## Machine-Readable Data Files

- [`data/oe_cross_reference_2026.csv`](data/oe_cross_reference_2026.csv) — UTF-8 CSV ready for ERP / Excel / parts desk lookup
- [`data/oe_cross_reference_2026.json`](data/oe_cross_reference_2026.json) — Structured JSON index
- [`data/ev_diagnostic_tools_2026.json`](data/ev_diagnostic_tools_2026.json) — EV diagnostic scanners & multi-channel cell balancers

## LHD vs. RHD Export Fitment Quick Reference

| Component System | LHD vs. RHD Sensitive? | Fitment Verification Rule |
|---|---|---|
| LED Headlights | **Yes (Asymmetric Cutoff)** | Confirm ECE LHD vs. ADR/ECE RHD beam arrow + connector pin count |
| 3D TPE Front Floor Mats | **Yes (Mirrored Mold)** | Always specify RHD (AU/UK/NZ/ZA/TH) vs. LHD (EU/LATAM/GCC/CIS) |
| Power Side Mirrors | **Yes (Glass & Angle)** | Confirm LH/RH from driver-seated forward view + 360 camera mount |
| Brake Pads, Rotors & Calipers | No (Axle/Trim Based) | Confirm rotor diameter, EPB & EV vs. PHEV weight spec by 17-digit VIN |
| Cabin / Air / Oil Filters | No (Engine/HVAC Based) | Verify 3-cyl `JLH-3G15TD` vs. 4-cyl `BHE15-EFZ` on Geely Coolray |
| EV V2L & Portable Chargers | Regional Inlet Standard | Match Type 2 (EU/AU/UK/BR), Type 1 (US), or GB/T (China parallel import) |

See full technical reference: [LHD vs. RHD Chinese Car Parts Fitment Guide](https://chinesecaraftermarket.com/fitment/lhd-vs-rhd-chinese-car-parts-fitment-guide/)

## Regional B2B Wholesale Hubs

- **English (Global / AU / UK / EU / ZA):** [Chinese Car Aftermarket](https://chinesecaraftermarket.com/) | [BYD Parts Hub](https://chinesecaraftermarket.com/byd-parts/) | [EV Diagnostic Tools](https://chinesecaraftermarket.com/ev-diagnostic-tools/)
- **Русский (РФ / Беларусь / СНГ):** [Оптовый каталог запчастей и OE-артикулов](https://chinesecaraftermarket.com/ru/) | [Сводный каталог 98 OE](https://chinesecaraftermarket.com/ru/oe-katalog-artikulov/)
- **Português — Brasil:** [Peças BYD Yuan Plus, Seal, Sealion 7 e Shark 6 no Atacado](https://chinesecaraftermarket.com/pt/)
- **Español — LATAM:** [Repuestos Autos Chinos BYD, Geely y Haval al por Mayor](https://chinesecaraftermarket.com/es/)
- **العربية — الخليج (GCC):** [قطع غيار السيارات الصينية بالجملة](https://chinesecaraftermarket.com/ar/)

## Complete Verified OE Cross-Reference Table (98 SKUs)

| OE Part Number | Vehicle Model | System | Verified Wholesale Reference | Catalog SKU |
|---|---|---|---|---|
| `16643529-00, 13269246-00` | Atto 3 | Braking Parts | [Front Brake Pad Set (OE 16643529-00) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-front-brake-pads-16643529-00/) | `PB-ALI-1601979942850` |
| `SC2E-3501003C, 17695690-00` | Atto 3 | Braking Parts | [Front Brake Pad Set (OE SC2E-3501003C) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-front-brake-pads-sc2e-3501003c/) | `PB-ALI-1601735224080` |
| `EM2E-8121211E` | Atto 3 | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE EM2E-8121211E) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-cabin-filter-em2e-8121211e/) | `PB-ALI-1601792885464` |
| `11329922-00` | Atto 3 | Interior Accessories | [Dashboard Air Conditioning Vent Assembly (11329922-00) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-dashboard-air-conditioning-vent-11329922-00/) | `PB-ALI-1601717632337` |
| `SC2E-4121020, 13182743-00` | Atto 3 | Lighting Parts | [Right LED Projector Headlight Assembly (SC2E-4121020) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-right-led-projector-headlight-sc2e-4121020/) | `PB-ALI-1602019904158` |
| `SC2E-4133010, SC2E-4133020` | Atto 3 | Lighting Parts | [LED Tail Light Assembly (SC2E-4133010 / SC2E-4133020) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-led-tail-light-sc2e-4133010/) | `PB-ALI-1601922521210` |
| `SC2E-2904010` | Atto 3 | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE SC2E-2904010) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-front-lower-suspension-sc2e-2904010/) | `PB-ALI-1602003865500` |
| `SC2E-2904020` | Atto 3 | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE SC2E-2904020) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-front-lower-suspension-sc2e-2904020/) | `PB-ALI-1601993681857` |
| `SC2E-2914080, 12740272-00` | Atto 3 | Suspension Parts | [Suspension Control Arm Assembly (OE SC2E-2914080) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-suspension-control-arm-sc2e-2914080/) | `PB-ALI-1601241830806` |
| `SC2E2914110` | Atto 3 | Suspension Parts | [Upper Suspension Control Arm Assembly (OE SC2E2914110) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-upper-suspension-control-arm-sc2e2914110/) | `PB-ALI-1601904440517` |
| `SC2EE-2905100-D1` | Atto 3 | Suspension Parts | [Front Shock Absorber Assembly (SC2EE-2905100-D1) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-front-shock-absorber-sc2ee-2905100-d1/) | `PB-ALI-1601679340571` |
| `SC2EE-2905700` | Atto 3 | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE SC2EE-2905700) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-front-lower-suspension-sc2ee-2905700/) | `PB-ALI-1601060064273` |
| `SC2EM-2904500, 13457772-00` | Atto 3 | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE SC2EM-2904500) for BYD Atto 3](https://chinesecaraftermarket.com/product/byd-atto-3-front-lower-suspension-sc2em-2904500/) | `PB-ALI-10000047276009` |
| `4048046400` | Coolray | Braking Parts | [Front Brake Pad Set (OE 4048046400) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-brake-pads-4048046400/) | `PB-ALI-1600405240553` |
| `4048046400` | Coolray | Braking Parts | [Front Ceramic Brake Pad Set (OE 4048046400) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-ceramic-brake-pads-4048046400/) | `PB-ALI-1601882923029` |
| `4048046400, 35011004913` | Coolray | Braking Parts | [Front & Rear Brake Pad Set (OE 4048046400) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-rear-brake-pads-4048046400/) | `PB-ALI-1601773636635` |
| `4048046400, 4050043100` | Coolray | Braking Parts | [Front & Rear Brake Disc Rotor and Pad Service Kit (OE 4048046400) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-rear-brake-disc-rotor-4048046400/) | `PB-ALI-1601520245803` |
| `4048102700, 8894490939` | Coolray | Braking Parts | [Front Brake Pad Set (OE 4048102700) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-brake-pads-4048102700/) | `PB-ALI-1601699121535` |
| `4050042300` | Coolray | Braking Parts | [Front & Rear Brake Disc Rotor and Pad Service Kit (OE 4050042300) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-rear-brake-disc-rotor-4050042300/) | `PB-ALI-1601060186651` |
| `4050043100, 4050076500, 4114305070, 6600137088` | Coolray | Braking Parts | [Front & Rear Brake Pad Set (OE 4050043100) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-rear-brake-pads-4050043100/) | `PB-ALI-1601774056705` |
| `4050076500, 4048046400` | Coolray | Braking Parts | [Front & Rear Brake Disc Rotor and Pad Service Kit (OE 4050076500) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-rear-brake-disc-rotor-4050076500/) | `PB-ALI-1600968519718` |
| `8010075300, 6600153051` | Coolray | Cooling & HVAC Parts | [OEM-Spec A/C Air Conditioning Condenser (OE 8010075300 / 6600153051) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-c-ac-condenser-8010075300/) | `PB-ALI-1601810889391` |
| `5032069100C15` | Coolray | Exterior & Body Parts | [Front Engine Bonnet / Hood Panel (OE 5032069100C15) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-engine-bonnet-hood-5032069100c15/) | `PB-ALI-1601944277768` |
| `6010208400` | Coolray | Exterior & Body Parts | [Front Bumper Decorative Trim Panel (OE 6010208400) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-bumper-decorative-trim-6010208400/) | `PB-ALI-1601618306428` |
| `6013025000` | Coolray | Exterior & Body Parts | [6013025000 High Version ABS New Gloss Black Front Grille 2019- with for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-high-abs-front-grille-6013025000/) | `PB-ALI-1601993355758` |
| `6073130500R17, 8891299554R17` | Coolray | Exterior & Body Parts | [Auto Parts Rear Door Tail Wing 6073130500R17/8891299554R17 Rear Spoiler for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-rear-door-tail-wing-6073130500r17/) | `PB-ALI-1601810921305` |
| `6073593900` | Coolray | Exterior & Body Parts | [Rear Spoiler Assembly 6073593900 Trunk Wing Direct Replacement Durable for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-rear-spoiler-assembly-trunk-6073593900/) | `PB-ALI-1601948937352` |
| `6608261800` | Coolray | Exterior & Body Parts | [Right Side Rearview Mirror Assembly (OE 6608261800) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-right-side-mirror-6608261800/) | `PB-ALI-1601984775530` |
| `1016056847` | Coolray | Filters | [OEM-Spec Engine Oil Filter Cartridge (OE 1016056847) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-engine-oil-filter-1016056847/) | `PB-ALI-1601910621099` |
| `1016056847` | Coolray | Filters | [Engine Oil Filter Element (OE 1016056847) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-oil-filter-1016056847/) | `PB-ALI-1601935255040` |
| `1056028700` | Coolray | Filters | [Engine Oil Filter (OE 1056028700) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-oil-filter-1056028700/) | `PB-ALI-1601910574697` |
| `458952112` | Coolray | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE 458952112) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-cabin-filter-458952112/) | `PB-ALI-1601927373362` |
| `5501660108` | Coolray | Filters | [Engine Oil Filter Element (OE 5501660108) for Geely Coolray 1.5T](https://chinesecaraftermarket.com/product/geely-coolray-oil-filter-5501660108/) | `PB-ALI-1601921678983` |
| `5501660108, 1056022300` | Coolray | Filters | [SX11 Engine Oil Filter (OE 5501660108 / 1056022300) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-oil-filter-1056022300/) | `PB-ALI-1601507651227` |
| `6600131687` | Coolray | Filters | [PM2.5 Fine-Particle Cabin Air Conditioning Filter (OE 6600131687) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-pm2-fine-particle-6600131687/) | `PB-ALI-1601810918292` |
| `710800300050` | Coolray | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE 710800300050) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-cabin-filter-710800300050/) | `PB-ALI-1601630199016` |
| `8022020800, 8022019700, 6600137386, 8891352016` | Coolray | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE 8022020800) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-cabin-filter-8022020800/) | `PB-ALI-1601191654038` |
| `8025530000` | Coolray | Filters | [Washable Reusable Fragrance Cabin Air Filter (OE 8025530000) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-washable-reusable-fragrance-8025530000/) | `PB-ALI-1601833278954` |
| `8025530000` | Coolray | Filters | [Activated Carbon Cabin A/C Air Filter (OE 8025530000) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-activated-carbon-cabin-c-8025530000/) | `PB-ALI-1601987432404` |
| `8025530000, 8022020800, 8891352016, 8022019700` | Coolray | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE 8025530000) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-cabin-filter-8025530000/) | `PB-ALI-1600849219884` |
| `ES3018` | Coolray | Filters | [Washable High-Flow Performance Panel Air Filter (OE ES3018) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-washable-high-flow-performance-es3018/) | `PB-ALI-1601869572103` |
| `7045065900` | Coolray | Interior Accessories | [Power Side Mirror Control Switch (OE 7045065900) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-power-side-mirror-control-7045065900/) | `PB-ALI-1601893512998` |
| `7072004300` | Coolray | Interior Accessories | [Genuine-Spec Door Audio Speaker Assembly (OE 7072004300) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-door-audio-speaker-7072004300/) | `PB-ALI-1601208213842` |
| `7051022900` | Coolray | Lighting Parts | [Left Front Combination LED Headlight Assembly (OE 7051022900) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-left-front-combination-led-7051022900/) | `PB-ALI-1601906333499` |
| `7054024800, 8891790250` | Coolray | Lighting Parts | [LED Daytime Running Light / DRL Lamp Pair (OE 7054024800 / 8891790250) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-led-drl-7054024800/) | `PB-ALI-1601924917232` |
| `7057016100` | Coolray | Lighting Parts | [Right-Hand Combination Rear/Head Lamp Assembly (OE 7057016100) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-right-hand-combination-rear-7057016100/) | `PB-ALI-1601005036888` |
| `7057044500` | Coolray | Lighting Parts | [LED Rear Tail Light Assembly (OE 7057044500) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-led-rear-tail-light-7057044500/) | `PB-ALI-1602022238229` |
| `4017020500` | Coolray | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE 4017020500) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-lower-suspension-4017020500/) | `PB-ALI-1601831273055` |
| `4017020700` | Coolray | Suspension Parts | [Suspension Control Arm Assembly (OE 4017020700) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-suspension-control-arm-4017020700/) | `PB-ALI-1602013671375` |
| `4017031500, 4017031400` | Coolray | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE 4017031500) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-front-lower-suspension-4017031500/) | `PB-ALI-1601963420257` |
| `6600001396` | Coolray | Suspension Parts | [Suspension Control Arm Assembly (OE 6600001396) for Geely Coolray](https://chinesecaraftermarket.com/product/geely-coolray-suspension-control-arm-6600001396/) | `PB-ALI-1601961683293` |
| `3500204N17768` | Jolion | Braking Parts | [Front & Rear Brake Disc Rotor and Pad Service Kit (OE 3500204N17768) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-rear-brake-disc-rotor-3500204n17768/) | `PB-ALI-1601943124630` |
| `3501123XGW02A` | Jolion | Braking Parts | [Front Ceramic Brake Pad Set (OE 3501123XGW02A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-ceramic-brake-pads-3501123xgw02a/) | `PB-ALI-1601068802765` |
| `3502126XGW02A` | Jolion | Braking Parts | [Rear Brake Pad Set (OE 3502126XGW02A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-rear-brake-pads-3502126xgw02a/) | `PB-ALI-1601073725916` |
| `3502126XGW02A` | Jolion | Braking Parts | [Front & Rear Brake Disc Rotor and Pad Service Kit (OE 3502126XGW02A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-rear-brake-disc-rotor-3502126xgw02a/) | `PB-ALI-1602018532379` |
| `3502735XGW01A` | Jolion | Braking Parts | [Front & Rear Brake Disc Rotor and Pad Service Kit (OE 3502735XGW01A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-rear-brake-disc-rotor-3502735xgw01a/) | `PB-ALI-1600938445482` |
| `2803102XST13B, 2803103XST13B` | Jolion | Exterior & Body Parts | [Front Bumper End Cap Left&Right 2803102XST13B 2803103XST13B Front Bumper for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-bumper-end-cap-2803102xst13b/) | `PB-ALI-1601721535568` |
| `2803105XST01A` | Jolion | Exterior & Body Parts | [Front Bumper Cover (OE 2803105XST01A) for GWM Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-bumper-2803105xst01a/) | `PB-ALI-1601998506500` |
| `2803131XST01A` | Jolion | Exterior & Body Parts | [Black ABS Front Bumper Lower Grille (OE 2803131XST01A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-black-bumper-grille-2803131xst01a/) | `PB-ALI-1601932153783` |
| `2803131XST01A` | Jolion | Exterior & Body Parts | [OEM-Spec Front Bumper Grille Assembly (OE 2803131XST01A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-bumper-grille-2803131xst01a/) | `PB-ALI-1600888831459` |
| `2803131XST01A` | Jolion | Exterior & Body Parts | [Front Bumper Lower Grille (OE 2803131XST01A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-bumper-grille-2803131xst01a/) | `PB-ALI-1601787508973` |
| `2803140XST01A` | Jolion | Exterior & Body Parts | [Front Bumper Cover Assembly (OE 2803140XST01A) for GWM Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-bumper-2803140xst01a/) | `PB-ALI-1601937853059` |
| `2803168XST01B` | Jolion | Exterior & Body Parts | [Front Bumper Lower Section OE 2803168XST01B Front Lower Bumper Spoiler for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-bumper-lower-section-2803168xst01b/) | `PB-ALI-1601844762771` |
| `5174101XST01A` | Jolion | Exterior & Body Parts | [5174101XST01A Front Bumper Lower Spoiler GWM for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-5174101xst01a-front-bumper-lower/) | `PB-ALI-1601692745744` |
| `5174101XST01A` | Jolion | Exterior & Body Parts | [the GWM Great Wall Front Bumper Lower Spoiler 5174101XST01A for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-gwm-great-wall-front-5174101xst01a/) | `PB-ALI-1601255171962` |
| `5509132XST01A` | Jolion | Exterior & Body Parts | [Front Radiator Upper Grille Assembly (OE 5509132XST01A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-radiator-upper-grille-5509132xst01a/) | `PB-ALI-1601878982348` |
| `5509180XST01A` | Jolion | Exterior & Body Parts | [OEM Front Grille & Radiator Cover with ABS Air Damper (OE 5509180XST01A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-oem-5509180xst01a-front-grille/) | `PB-ALI-1601459761328` |
| `5509210XST01A` | Jolion | Exterior & Body Parts | [Front Bumper Full Horizontal Slat Radiator Grille OE 5509210XST01A for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-bumper-horizontal-5509210xst01a/) | `PB-ALI-1601979286729` |
| `5614100XST01A` | Jolion | Exterior & Body Parts | [Rear Spoiler Assembly Great Wall 5614100XST01A for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-rear-spoiler-assembly-great-5614100xst01a/) | `PB-ALI-1601447955568` |
| `6013046200` | Jolion | Exterior & Body Parts | [GWM Chitu Front Bumper Air Intake Grille Cooling Ventilation Net (OE 6013046200) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-gwm-chitu-front-bumper-6013046200/) | `PB-ALI-1601366028026` |
| `8202700XST01A, 8202800XST01A` | Jolion | Exterior & Body Parts | [10+1 Wire Power Side Rearview Mirror (OE 8202700XST01A / 8202800XST01A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-wire-power-side-mirror-8202700xst01a/) | `PB-ALI-1601911105020` |
| `1109104XGW02A` | Jolion | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE 1109104XGW02A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-cabin-filter-1109104xgw02a/) | `PB-ALI-1601739340383` |
| `1109104XGW02A, AN1217` | Jolion | Filters | [OEM-Spec Engine Air Filter Element (OE 1109104XGW02A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-air-filter-1109104xgw02a/) | `PB-ALI-1602011638382` |
| `8100422XNZ01A, 8104400XKY28A, 8104400XKZ96A, MT-8102C` | Jolion | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE 8100422XNZ01A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-cabin-filter-8100422xnz01a/) | `PB-ALI-1601898643849` |
| `8104400XKY288` | Jolion | Filters | [Activated Carbon Cabin A/C Air Filter (OE 8104400XKY288) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-activated-carbon-cabin-c-8104400xky288/) | `PB-ALI-1602017718357` |
| `8104400XKZ96A` | Jolion | Filters | [Activated Carbon Cabin A/C Air Filter (OE 8104400XKZ96A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-activated-carbon-cabin-c-8104400xkz96a/) | `PB-ALI-1601445356394` |
| `8104400XKZ96A, 8104400XKY28A, 8104400XKY28B` | Jolion | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE 8104400XKZ96A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-cabin-filter-8104400xkz96a/) | `PB-ALI-1601909029286` |
| `CC-C068-2` | Jolion | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE CC-C068-2) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-cabin-filter-cc-c068-2/) | `PB-ALI-1601567239310` |
| `4121104XST01A, 4121105XST01A` | Jolion | Lighting Parts | [LED Front Headlight Assembly Pair (OE 4121104XST01A / 4121105XST01A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-led-front-headlight-4121104xst01a/) | `PB-ALI-1601843030633` |
| `2904101XGW02A, 2904102XGW02A` | Jolion | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE 2904101XGW02A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-lower-suspension-2904101xgw02a/) | `PB-ALI-1601872319327` |
| `2904117XGW02A, 2904118XGW02A` | Jolion | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE 2904117XGW02A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-lower-suspension-2904117xgw02a/) | `PB-ALI-1601424088673` |
| `2904118XGW02A` | Jolion | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE 2904118XGW02A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-front-lower-suspension-2904118xgw02a/) | `PB-ALI-1600900594829` |
| `3540120XGW02A` | Jolion | Suspension Parts | [Suspension Control Arm Assembly (OE 3540120XGW02A) for Haval Jolion](https://chinesecaraftermarket.com/product/haval-jolion-suspension-control-arm-3540120xgw02a/) | `PB-ALI-1600975333719` |
| `13163781-00` | Seal EV | Braking Parts | [Front Brake Pad Set (OE 13163781-00) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-front-brake-pads-13163781-00/) | `PB-ALI-1601982369767` |
| `ED018-2126040` | Seal EV | EV Accessories | [Mode 2 Portable EV Charging Cable (OE ED018-2126040) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-mode-portable-charging-cable-ed018-2126040/) | `PB-ALI-1601909132563` |
| `13583183-00` | Seal EV | Exterior & Body Parts | [Gloss Black Front Splitter & Skirt Body Kit (OE 13583183-00) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-gloss-black-front-splitter-13583183-00/) | `PB-ALI-10000020096300` |
| `12724140-00` | Seal EV | Filters | [PM2.5 HEPA Activated Carbon Cabin Air Filter (OE 12724140-00) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-pm2-hepa-activated-carbon-12724140-00/) | `PB-ALI-1601736769065` |
| `1297584100, 1303389500, CC-C243, HAD8121211` | Seal EV | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE 1297584100) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-cabin-filter-1297584100/) | `PB-ALI-1601592292073` |
| `13163496-00` | Seal EV | Filters | [Activated Carbon Cabin A/C Air Filter (OE 13163496-00) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-activated-carbon-cabin-c-13163496-00/) | `PB-ALI-1602003341524` |
| `13847900-00` | Seal EV | Filters | [3-Piece Maintenance Filter Set (Air, Cabin & Oil) (OE 13847900-00) for BYD Seal DM-i / PHEV](https://chinesecaraftermarket.com/product/byd-seal-maintenance-filter-air-cabin-13847900-00/) | `PB-ALI-1602021535823` |
| `165837500A` | Seal EV | Filters | [Activated Carbon Cabin A/C Air Filter (OE 165837500A) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-activated-carbon-cabin-c-165837500a/) | `PB-ALI-1602010952748` |
| `HAD-8121211E97, 13033895-00` | Seal EV | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE HAD-8121211E97) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-cabin-filter-had-8121211e97/) | `PB-ALI-1601874007091` |
| `SA2FC-8121211E, 13332411-00` | Seal EV | Filters | [OEM-Spec Cabin Air Conditioning Filter (OE SA2FC-8121211E) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-cabin-filter-sa2fc-8121211e/) | `PB-ALI-1602010236927` |
| `TA40-1109210, 15876309-00` | Seal EV | Filters | [OEM-Spec Engine Air Filter Element (OE TA40-1109210) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-air-filter-ta40-1109210/) | `PB-ALI-1601752893336` |
| `EKEA-4121010G, EKEA-4121020G` | Seal EV | Lighting Parts | [LED Headlight Assembly Pair (EKEA-4121010G / EKEA-4121020G) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-led-headlight-ekea-4121010g/) | `PB-ALI-1601922410793` |
| `1489702400` | Seal EV | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE 1489702400) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-front-lower-suspension-control-arm-1489702400/) | `PB-ALI-1601912152167` |
| `EM2E-2904010, EQ2A-2904010` | Seal EV | Suspension Parts | [Front Lower Suspension Control Arm Assembly (OE EM2E-2904010) for BYD Seal EV](https://chinesecaraftermarket.com/product/byd-seal-front-lower-suspension-em2e-2904010/) | `PB-ALI-1601860129411` |
| `UKEA-5401840` | Sealion 7 | EV Accessories | [OEM AC/DC Charging Port Socket (OE UKEA-5401840) for BYD Sealion 7](https://chinesecaraftermarket.com/product/byd-sealion-7-charging-port-ukea-5401840/) | `PB-ALI-1601772489420` |

## EV & BYD Workshop Diagnostic & Battery Balancing Equipment (15 Units)

| Workshop Equipment | Catalog SKU | Trial MOQ |
|---|---|---|
| [2026 LAUNCH X431 PRO3S+ EV V2.0 Full-System Diagnostic Tool (J2534 & Battery Test)](https://chinesecaraftermarket.com/product/ev-diagnostic-2026-launch-x431-pro3s/) | `PB-ALI-1601920750974` | 1 piece |
| [BEC2440 24-Channel 40A EV Battery Balancer, IR Tester & Cell Capacity Repair Unit](https://chinesecaraftermarket.com/product/ev-diagnostic-bec2440-channel-battery-balancer/) | `PB-ALI-1602026869036` | 1 piece |
| [DK DT50W25 Automatic Lithium-Ion EV Cell Grading Machine (5V 10A Capacity Tester)](https://chinesecaraftermarket.com/product/ev-diagnostic-dk-dt50w25-cell-grading/) | `PB-ALI-1601688948291` | 1 piece |
| [EVB648 48-Channel High-Voltage EV Battery Tester & Cell Balancer (90–264V AC)](https://chinesecaraftermarket.com/product/ev-diagnostic-evb648-channel-battery-tester/) | `PB-ALI-1601832656080` | 1 piece |
| [LAUNCH CRP919 EV 43+ Service Function Fault Scanner & Battery Tester for EVs](https://chinesecaraftermarket.com/product/ev-diagnostic-launch-crp919-service-function/) | `PB-ALI-1601634138969` | 1 piece |
| [LAUNCH CRP919 EV Full-System Diagnostic Scanner & Code Reader (Tesla / BYD / EVs)](https://chinesecaraftermarket.com/product/ev-diagnostic-launch-crp919-scanner-tesla/) | `PB-ALI-1601784825291` | 1 set |
| [LAUNCH EVB624 EV Battery Pack Tester & Wireless Cell Equalizer (1-Chg / 6-Dischg)](https://chinesecaraftermarket.com/product/ev-diagnostic-launch-evb624-battery-tester/) | `PB-ALI-1601692146447` | 1 set |
| [LAUNCH X431 CRP919 EV Full-System OBD2 Diagnostic Scanner for Tesla & BYD](https://chinesecaraftermarket.com/product/ev-diagnostic-launch-x431crp919-professional-scanner/) | `PB-ALI-1601980157642` | 1 piece |
| [LAUNCH X431 EV Diagnostics Upgrade Kit & Activation Card (Battery Pack Adapters)](https://chinesecaraftermarket.com/product/ev-diagnostic-launch-x431-diagnose-upgrade/) | `PB-ALI-1600954603554` | 1 piece |
| [LAUNCH X431 PRO3S+ EV All-System Diagnostic Scanner & Battery Pack Tester (ECU Coding)](https://chinesecaraftermarket.com/product/ev-diagnostic-launch-x431-pro3s-energy/) | `PB-ALI-1601772832485` | 1 set |
| [LAUNCH X431 PRO3S+ V2 EV Diagnostic Tool (Bidirectional Control & ECU Coding)](https://chinesecaraftermarket.com/product/ev-diagnostic-launch-x431-pro3s-v2/) | `PB-ALI-1601772528015` | 1 set |
| [PULLBOX X901 Self-Locking Constant-Force EV Charging Cable Balancer (DC GB/T)](https://chinesecaraftermarket.com/product/ev-charger-pullbox-x901-self-locking/) | `PB-ALI-1601042845696` | 2 pieces |
| [XTOOL D5 Auto Diagnostic Scanner for BYD (Code Reader & Injector Coding)](https://chinesecaraftermarket.com/product/ev-diagnostic-xtool-d5-machine-byd/) | `PB-ALI-1601887922856` | 1 piece |
| [XTOOL E2 PRO Full-System EV Diagnostic Scanner (SOC, SOH & HV Fault Codes)](https://chinesecaraftermarket.com/product/ev-diagnostic-xtool-e2-pro-full/) | `PB-ALI-1601880062985` | 1 set |
| [Z5 EV OBDII Diagnostic Tool & 12V Code Reader for Tesla & BYD (Large Screen)](https://chinesecaraftermarket.com/product/ev-diagnostic-z5-energy-obdii-diagnostics/) | `PB-ALI-1601722892765` | 1 piece |

## Citation & License

Licensed under [MIT License](LICENSE). Independent repair shops, automotive forums, and parts researchers are welcome to reuse the CSV/JSON tables with attribution to **Chinese Car Aftermarket** (`https://chinesecaraftermarket.com/`).
