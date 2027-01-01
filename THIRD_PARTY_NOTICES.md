# Third-party notices

This file covers only the parts of this repository listed here. It is not a license for the rest of the repository.

## elden-ring-weapon-calculator

Source: https://github.com/ThomasJClark/elden-ring-weapon-calculator (weapon data for game version 1.17)

Files with data converted from it:

- `data/reg_weapons.parquet`
- `data/reg_base_attack.parquet`
- `data/reg_scaling.parquet`
- `data/reg_aec.parquet`
- `data/reg_weapon_graph.parquet`
- `data/calc_graph.parquet`, except graph 11

SQL based on its attack rating code: the macros `ar`, `ar_all` and `catalyst_scaling` in `sql/schema.sql` and `sql/schema_elden_ring_qualified.sql`.

Its notice, copied from the file `COPYING` in that repository:

```
Copyright (c) 2022 Tom Clark <tom@tclark.io>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
