# Christmas Garland for Power BI (Deneb)

Animated Christmas decorations for a Power BI report, built with native Vega marks and signals. Each garland has a transparent background, multicoloured lights, pine, mistletoe, holly, red berries and poinsettias.

## Files

| Feature | Optimised | Full animation |
|---|---|---|
| Full-width banner · 20 lights | [Banner JSON](christmas_garland_optimised.json) | [Banner JSON](christmas_garland_full_animation.json) |
| Top-centre arc · 9 lights | [Arc JSON](christmas_garland_arc_optimised.json) | [Arc JSON](christmas_garland_arc_full_animation.json) |
| Recommended use | Everyday reports, lower CPU workload | Decorative reports, smoother animation |
| Timer interval | 200 ms | 50 ms |
| Target update rate | 5 Hz | 20 Hz |
| Wire sample points | 33 | 241 |
| Wire and foliage movement | Static | Animated |
| Berry and flower movement | Static | Follows wire |
| Bulb brightness and sway | Animated | Animated |
| Glow layers | 1 | 3 |
| Seasonal visibility | DAX-controlled | DAX-controlled |

The optimised version is recommended for most reports. Actual frame rates and CPU usage depend on the host environment.

For the top-centre arc, start with a **360 × 100 px** Deneb visual and centre it horizontally at the top of the page. The wire follows the bottom 90° of an ellipse, with a flower at each end and a gold light at the lowest point. Resize the visual to adjust the span. The full animation gently raises and lowers the centre while the ends stay anchored.

## Switch between an arc and a line

In Deneb’s **Specification** editor, find the first signal, `layout`. Set its value to `"arc"` for a curved garland or `"line"` for a straight one, then select **Apply**.

```json
{"name": "layout", "value": "line"}
```

All four files support both layouts. The compact files start in arc mode with nine lights. The full-width banners start in line mode with 20 lights. Switching layouts keeps the bulb count, animation settings and seasonal control.

## Prerequisites

- Power BI Desktop or a report editing environment with Deneb installed.
- A Deneb visual configured to use **Vega**.
- At least one measure in Deneb’s **Values** well so Power BI can save the visual settings. [Deneb setup guide](https://deneb.guide/docs/simple-example)

## 1. Create the DAX measure

For an always-visible garland or a first test, select **New measure** and enter `Show Christmas = 1`. If you already have a seasonal measure, you can use `previewMode` in step 3 to test it.

For seasonal visibility, use this formula for the same measure.

```dax
Show Christmas =
VAR TodayDate = TODAY()
RETURN
    IF(
        MONTH(TodayDate) = 12 &&
        DAY(TodayDate) >= 10 &&
        DAY(TodayDate) <= 26,
        1,
        0
    )
```

The measure repeats the visibility rule every year:

| Date | Value | Decoration |
|---|---:|---|
| 1 January–9 December | 0 | Hidden |
| 10–26 December (inclusive) | 1 | Visible and animated |
| 27–31 December | 0 | Hidden |

Use a measure rather than a calculated column to avoid tying the result to a model refresh. The measure still needs to be re-evaluated by Power BI to reflect a new date.

### Optional: Sydney summer date

If you need the Christmas period to follow Sydney midnight in Power BI Service, the following measure uses UTC+11, which applies in Sydney throughout December under current daylight-saving rules. This is suitable for this December-only rule, not a general-purpose year-round Sydney time conversion.

```dax
Show Christmas =
VAR SydneyDate = UTCNOW() + 11 / 24
RETURN
    IF(
        MONTH(SydneyDate) = 12 &&
        DAY(SydneyDate) >= 10 &&
        DAY(SydneyDate) <= 26,
        1,
        0
    )
```

Use only one of the two measures.

## 2. Configure Deneb

1. Add a Deneb visual to your report page.
2. Drag `Show Christmas` into **Values**. Keep the display name exactly `Show Christmas` for seasonal control.
3. Open the Deneb editor and choose **Vega** and an empty specification.
4. Open the preferred JSON file in a text editor, copy its complete contents and paste them into the Deneb Specification editor.
5. Apply the specification and select **Canvas** as the renderer if available.
6. Centre the arc at the top of the report or stretch the banner across the page.

Suggested Power BI formatting:

| Setting | Value |
|---|---|
| Visual width | 360 px for the arc or report width for the banner |
| Visual height | 100 px for the arc or 100–110 px for the banner |
| Background | Off or 100% transparent |
| Title, border and shadow | Off |
| Visual header | Hide where practical |
| Renderer | Canvas |

Deneb supplies the width and height when you resize the visual. The banner spans the full width. The compact files leave a small margin for the end flowers in both layouts. Vega’s `autosize: "none"` keeps the dimensions stable while the lights move. The dimensions in `config` are for standalone Vega previews. [Deneb sizing](https://deneb.guide/docs/scrolling-overflow)

## 3. Test the decoration

To preview outside the Christmas period, find this signal in the JSON:

```json
{"name": "previewMode", "value": false}
```

Change its value to `true`, apply the specification and inspect the result. Restore `false` before publishing.

To test the data-driven visibility independently, temporarily use a measure returning `1` or `0` with the same name. Verify that the visual shows the garland for `1` and becomes transparent for `0`, then restore the date-based DAX.

## 4. Customise the design

Edit the signal values near the top of your chosen JSON file.

| Signal | Default | Purpose |
|---|---|---|
| `layout` | `"line"` banner, `"arc"` compact | Select a horizontal line or a quarter-ellipse. |
| `bulbCount` | 20 banner, 9 compact | Use a positive integer. An odd count places a bulb at the centre. |
| `leafDensity` | 5 | Foliage density |
| `leafSize` | 1 | Leaf scale |
| `animationSpeed` | 1.6 | Animation speed multiplier |
| `swayAmount` | 4 | Bulb sway in degrees |
| `wireSag` | 0 | Banner only. Keep at zero for a straight line or set a small positive value for a slight dip in line mode. |
| `arcDepth` | 0.36 | Arc drop as a fraction of visual height, limited by the space available for lights |
| `previewMode` | false | Override seasonal visibility |
| `palette` | See JSON | Colours repeat across the banner and mirror across the compact garland |

Default banner palette

```json
["#FF304F", "#FFD54A", "#25DB76", "#369BFF", "#FFF3C4"]
```

The foliage varieties, berries and poinsettias are implemented directly in the datasets and mark paths, rather than independent on/off signals. Changing these requires editing the corresponding marks or data transforms.

For lower animation overhead, increase the `frame` timer's `throttle` from `200` to `300` or `500` in the optimised file. Motion will become less smooth.

## 5. Seasonal visibility and performance

All four specifications read the first row of Deneb's `dataset` through the `season` signal.

```json
{
  "name": "season",
  "update": "previewMode || length(data('dataset')) == 0 || !isDefined(data('dataset')[0]['Show Christmas']) || toNumber(data('dataset')[0]['Show Christmas']) == 1"
}
```

With no bound dataset, or with no field named exactly `Show Christmas`, the garland is visible by default. A valid value of `1` shows it and `0` hides it. Outside the season, decoration sequence datasets have zero rows, and the animation timer returns its existing frame value rather than advancing it. The timer remains registered and may still invoke callbacks; this is not a guarantee of zero CPU usage. No separate calendar timer or external images are needed.

The visual container itself remains on the report page, even when its contents are transparent. Avoid placing it over interactive visuals because it may intercept pointer events.

A continuously open report may not change visibility exactly at midnight until Power BI re-evaluates the measure and sends updated data to Deneb. Reloading the report can help trigger that evaluation.

## 6. Troubleshooting

| Symptom | Suggested check |
|---|---|
| Blank visual | Check that **Values** contains a measure, select **Vega**, and paste the entire JSON into **Specification**. Set `previewMode` to `true` to bypass the date check. |
| Visible outside Christmas | Restore `previewMode` to `false`; check the measure and refresh the report visual. |
| Animation is not moving | Check Deneb errors and renderer settings; test in Desktop and Service. |
| Animation is slow | Use the optimised version, increase throttle, or reduce foliage density and bulb count. |
| Garland is clipped | Increase the visual height or reduce leaf size and wire sag. |
| Background is not transparent | Disable the Power BI visual background, border and shadow. |
| Visibility changes at an unexpected time | Review Power BI date evaluation, time zone and report refresh behaviour. |

## Validation and limitations

Browser tests with Vega 5.31 and 6.2 verified all 20 banner bulbs, edge-to-edge Canvas rendering at widths from 320 to 1920 px, SVG bulb positions, animation changes and the seasonal toggle. Vega tests for the nine-light arcs checked the curve, animation, seasonal toggle and clearance around the decorations at sizes from 200 × 60 to 540 × 88 px. The tests supplied viewport dimensions as Deneb does. Testing inside Power BI is still pending. Target update rates are nominal.

## References

- [Deneb documentation](https://deneb.guide/)
- [Vega documentation](https://vega.github.io/vega/docs/)
- [Vega online editor](https://vega.github.io/editor/)
