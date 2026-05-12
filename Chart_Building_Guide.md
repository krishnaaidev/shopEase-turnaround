# Chart Building Guide – Task 14: ShopEase Case Study

This guide provides step-by-step instructions to re-create the four key charts
from the presentation using Microsoft Excel and PowerPoint.

## Prerequisites
- Open `Dataset.xlsx`. Each chart’s data is on a separate sheet.
- All charts can be built in Excel and then copied into PowerPoint
  (*Paste Special → Keep Source Formatting & Link Data*).

---

## Chart 1: Dual-Axis Line Chart (NPS vs. Weekly Sales)
**Slide 3 — “The Big Picture”**

**Data Sheet:** `WeeklySalesNPS`

### Steps
1. Select the entire data range (WeekStart, NPS_Score, Comp_Sales_Pct_Change).
2. **Insert → Line Chart → 2-D Line**.
3. Right-click the `Comp_Sales_Pct_Change` line → **Format Data Series**.
4. Choose **Secondary Axis**. Now NPS uses the left axis, sales % uses the right.
5. Adjust axis scales to highlight the drop:
   - Left axis (NPS): Min 50, Max 70
   - Right axis (Sales %): Min -8, Max +4
6. Add a **Chart Title**: `Q1 2026: NPS & Comp Sales Trend`.
7. In PowerPoint, draw a red arrow shape pointing to the Jan/Feb decline and add
   text: *“The cliff happened here.”*

---

## Chart 2: Conversion Rate by Hour Bar Chart
**Slide 4 — “The 3–5 PM Frustration Gap”**

**Data Sheet:** `ConversionRateByHour`

### Steps
1. Select the two columns `Hour_Slot` and `Conversion_Rate`.
2. **Insert → Column Chart → Clustered Column**.
3. Click once on the 3–4 PM bar, then click again to select only that bar.
   - Right-click → **Format Data Point** → Fill: **Red**.
   - Repeat for the 4–5 PM bar.
   - All other bars: light grey (`#F2F2F2`) or brand colour.
4. Remove gridlines and chart border.
5. Add a **Data Label** to the red bars showing the exact percentage.
6. Title: `In‑Store Conversion Rate by Hour – Q1 2026`

---

## Chart 3: Word Cloud from NPS Comments
**Slide 5 — “The Broken Promise”**

There is no native Word Cloud in Excel. Use a free web tool.

### Method (wordclouds.com)
1. Go to [wordclouds.com](https://www.wordclouds.com) (no sign‑up).
2. Click **Word list → Paste text**.
3. Paste the weighted phrase list from the `WordCloud_PhraseList.txt`
   (also provided below). The weighting is already handled by repetition.
4. Click **Apply** and then download the cloud as a **PNG**.
5. Insert the PNG into your PowerPoint slide.
6. Add a text box with the stat:
   *“43% of detractors mention ‘app said it was there’”*

### Weighted phrase list
out of stock
app said it was there
out of stock
app said it was there
out of stock
app said it was there
couldn't find anyone to help
couldn't find anyone to help
long queue
wasted time
out of stock
app said it was there
out of stock
app said it was there
couldn't find anyone to help
out of stock
app said it was there


> For full accuracy, “out of stock” and “app said it was there” should each appear
> 43 times, and “couldn’t find anyone to help” 28 times.
> Copy‑paste the block above multiple times, or use Excel to auto‑repeat.

---

## Chart 4: Store NPS Heat Map
**Slide 6 — “10 Stores, 55% of the Pain”**

**Data Sheet:** `StoreNPS`

### Steps (done directly in PowerPoint)
1. In PowerPoint, insert a **Table: 5 columns × 5 rows**.
   - That gives you 25 cells, one per store.
2. Type the store name and NPS score into each cell (e.g., `Store A – 32`).
3. Remove all table borders (Table Design → Borders → No Border).
4. Select each cell and fill it with the corresponding colour:
   - **NPS 0‑40 → Red**
   - **NPS 41‑55 → Yellow**
   - **NPS 56+ → Green**
5. Centre text, make it white for dark cells, dark for yellow/light cells.
6. Add a slide title: `Store NPS Heat Map – Q1 2026`
7. Optional: Add a text box: *“10 worst stores hold 55% of total NPS decline”*

---

*End of guide.*