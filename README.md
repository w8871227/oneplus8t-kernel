# OnePlus 8T SM8250 kernel

Integrated source tree for OnePlus 8T (KB2000 / 19805) running OOS 13.1.

## Layout

- `kernel/msm-4.19`: OnePlus SM8250 kernel and overlaid techpack sources.
- `vendor`: Qualcomm and OPLUS modules, drivers, and devicetree sources.

## Upstream baseline

Both source repositories use branch `oneplus/sm8250_t_13.1_op9r`:

- `android_kernel_oneplus_sm8250` at
  `c08a8d16409fa64f49e0a5c7c6c92057355868b8`
- `android_kernel_modules_and_devicetree_oneplus_sm8250` at
  `5ffc381ce2ca44331d7ba28556ba17369c76588d`

The initial import is a source snapshot, not a merge of the upstream Git
histories. Integration, backports, and fixes are committed separately.
