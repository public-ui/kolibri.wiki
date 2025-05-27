## Ist-Zustand

Tickets:
- https://github.com/public-ui/kolibri/issues/7767

Links:
- https://www.w3.org/TR/2011/WD-html5-20110525/the-input-element.html
- https://stackblitz.com/edit/vitejs-vite-kuamr7xv
- https://www.w3.org/TR/2011/WD-html5-20110525/common-input-element-attributes.html#dom-input-valueasdate
- https://www.w3.org/TR/2011/WD-html5-20110525/common-input-element-attributes.html#dom-input-valueasnumber

| Komponente                       | `_value`                       | `getValue`                                  | `onInput`                      | `onChange`                     | Bemerkungen                                |
|----------------------------------|--------------------------------|---------------------------------------------|--------------------------------|--------------------------------|--------------------------------------------|
| kol&#x2011;button                | `Stringified<StencilUnknown>`  | `Stringified<StencilUnknown> \| undefined`  | n/a                            | n/a                            | n/a                                        |
| kol&#x2011;button&#x2011;link    | `Stringified<StencilUnknown>`  | `Stringified<StencilUnknown> \| undefined`  | n/a                            | n/a                            | n/a                                        |
| kol&#x2011;combobox              | `string`                       | `string \| undefined`                       | `string`                       | `string`                       | n/a                                        |
| kol&#x2011;input&#x2011;checkbox | `Stringified<StencilUnknown>`  | `StencilUnknown`                            | `StencilUnknown`               | `StencilUnknown`               | n/a                                        |
| kol&#x2011;input&#x2011;color    | `string`                       | `string \| undefined`                       | `string`                       | `string`                       | n/a                                        |
| kol&#x2011;input&#x2011;date     | `Iso8601 \| Date \| null`      | `string \| Date \| undefined`               | `Date \| Iso8601`              | `Date \| Iso8601`              | n/a                                        |
| kol&#x2011;input&#x2011;email    | `string`                       | `string \| undefined`                       | `string`                       | `string`                       | n/a                                        |
| kol&#x2011;input&#x2011;file     | n/a                            | `FileList \| null \| undefined`             | `FileList \| null`             | `FileList \| null`             | n/a                                        |
| kol&#x2011;input&#x2011;number   | `number \| Iso8601 \| null`    | `string \| undefined`                       | `string`                       | `string`                       | [<sup>[1]</sup>](#user-content-footnote-1) |
| kol&#x2011;input&#x2011;password | `string`                       | `string \| undefined`                       | `string`                       | `string`                       | n/a                                        |
| kol&#x2011;input&#x2011;radio    | `StencilUnknown`               | `StencilUnknown \| undefined`               | `string \| number`             | `string \| number`             | n/a                                        |
| kol&#x2011;input&#x2011;range    | `number`                       | `number \| undefined`                       | `string`                       | `number`                       | [<sup>[2]</sup>](#user-content-footnote-2) |
| kol&#x2011;input&#x2011;text     | `string`                       | `string \| undefined`                       | `string`                       | `string`                       | n/a                                        |
| kol&#x2011;select                | `Stringified<W3CInputValue[]>` | `Stringified<W3CInputValue[]> \| undefined` | `Stringified<W3CInputValue[]>` | `Stringified<W3CInputValue[]>` | n/a                                        |
| kol&#x2011;single&#x2011;select  | `string`                       | `string \| undefined`                       | `string`                       | `string`                       | [<sup>[3]</sup>](#user-content-footnote-3) |
| kol&#x2011;textarea              | `string`                       | `string \| undefined`                       | `string`                       | `string`                       | n/a                                        |

## Soll-Zustand

| Komponente                    | `_value`         | `getValue`       | Default |
| ----------------------------- | ---------------- | ---------------- | :-----: |
| kol&#x2011;button             | `StencilUnknown` | `StencilUnknown` | `null`  |
| kol&#x2011;button&#x2011;link | `StencilUnknown` | `StencilUnknown` | `null`  |

| Komponente                       | `_value`                             | `getValue`                           | `onInput`                            | `onChange`                           | Default                | Bemerkungen                                                        |
| -------------------------------- | ------------------------------------ | ------------------------------------ | ------------------------------------ | ------------------------------------ | ---------------------- | ------------------------------------------------------------------ |
| kol&#x2011;combobox              | `string`                             | `string`                             | `string`                             | `string`                             | `''`                   | Wenn leer, ist es ein leerer String                                |
| kol&#x2011;input&#x2011;checkbox | `StencilUnknown`                     | `StencilUnknown`                     | `StencilUnknown`                     | `StencilUnknown`                     | `null`                 | Angehakt gibt den Value und und nicht angehakt gibt `null` zurück. |
| kol&#x2011;input&#x2011;radio    | `StencilUnknown`                     | `StencilUnknown`                     | `StencilUnknown`                     | `StencilUnknown`                     | `null`                 | n/a                                                                |
| kol&#x2011;select                | `StencilUnknown \| StencilUnknown[]` | `StencilUnknown \| StencilUnknown[]` | `StencilUnknown \| StencilUnknown[]` | `StencilUnknown \| StencilUnknown[]` | `StencilUnknown \| []` | n/a                                                                |
| kol&#x2011;single&#x2011;select  | `StencilUnknown`                     | `StencilUnknown`                     | `StencilUnknown`                     | `StencilUnknown`                     | `null`                 | [<sup>[3]</sup>](#user-content-footnote-3)                         |

| Komponente                     | `_value`              | `getValue`                   | `onInput`                    | `onChange`                   | Default | Bemerkungen                                                                          |
| ------------------------------ | --------------------- | ---------------------------- | ---------------------------- | ---------------------------- | :-----: | ------------------------------------------------------------------------------------ |
| kol&#x2011;input&#x2011;number | `NumberString` \| `number` | `number` \| `NumberString \| null` | `number` \| `NumberString \| null` | `number` \| `NumberString \| null` | `null`  | [<sup>[1]</sup>](#user-content-footnote-1)[<sup>[2]</sup>](#user-content-footnote-2) |
| kol&#x2011;input&#x2011;range  | `NumberString` \| `number` | `number` \| `NumberString \| null` | `number` \| `NumberString \| null` | `number` \| `NumberString \| null` | `null`  | [<sup>[2]</sup>](#user-content-footnote-2)                                           |

| Komponente                   | `_value`                  | `getValue`                | `onInput`                 | `onChange`                | Default | Bemerkungen |
| ---------------------------- | ------------------------- | ------------------------- | ------------------------- | ------------------------- | ------- | ----------- |
| kol&#x2011;input&#x2011;date | `Iso8601 \| Date \| null` | `Iso8601 \| Date \| null` | `Iso8601 \| Date \| null` | `Iso8601 \| Date \| null` | `null`  | n/a         |

| Komponente                       | `_value` | `getValue` | `onInput` | `onChange` | Default | Bemerkungen |
| -------------------------------- | -------- | ---------- | --------- | ---------- | ------- | ----------- |
| kol&#x2011;input&#x2011;email    | `string` | `string`   | `string`  | `string`   | `''`    | n/a         |
| kol&#x2011;input&#x2011;password | `string` | `string`   | `string`  | `string`   | `''`    | n/a         |
| kol&#x2011;input&#x2011;text     | `string` | `string`   | `string`  | `string`   | `''`    | n/a         |
| kol&#x2011;textarea              | `string` | `string`   | `string`  | `string`   | `''`    | n/a         |

| Komponente                    | `_value` | `getValue` | `onInput` | `onChange` | Default  | Bemerkungen                                  |
| ----------------------------- | -------- | ---------- | --------- | ---------- | -------- | -------------------------------------------- |
| kol&#x2011;input&#x2011;color | `string` | `string`   | `string`  | `string`   | `'#000'` | Standardwert `#000` wird genommen, wenn leer |

| Komponente                   | `_value` | `getValue` | `onInput`  | `onChange` | Default    | Bemerkungen |
| ---------------------------- | -------- | ---------- | ---------- | ---------- | ---------- | ----------- |
| kol&#x2011;input&#x2011;file | n/a      | `FileList` | `FileList` | `FileList` | `FileList` | n/a         |

## Anmerkungen

<sup name="footnote-1">[1]</sup> Siehe auch [#7125](https://github.com/public-ui/kolibri/issues/7125)  
<sup name="footnote-2">[2]</sup> Unterschiedliche Types für `onInput` und `onChange`; Siehe
auch [#6345](https://github.com/public-ui/kolibri/issues/6345)  
<sup name="footnote-3">[3]</sup> Values sind als `string` typed, die Optionen aber als `Option<StencilUnknown>[]`