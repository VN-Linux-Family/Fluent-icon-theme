# CaramOS branch

This is CaramOS's copy of [vinceliuice/Fluent-icon-theme](https://github.com/vinceliuice/Fluent-icon-theme)
(GPL-3.0, see COPYING), used by [caramos-looks](https://github.com/VN-Linux-Family/caramos-looks) for its
Windows-style look. Branch `caramos` started from upstream `master` at c8a244f.

Changes on this branch:

- Start button and distribution logos removed (`start-here*`). The Start button comes from the inherited theme,
  which draws the CaramOS logo.
- Links that pointed at the removed files are removed too (`xfce4-whiskermenu.svg`).

These changes are made by `tools/strip_logos.py` in caramos-looks. After merging from upstream, run
`strip_logos.py <this checkout> --apply` again; without `--apply` it lists anything left and exits 1.

All credit for the icons goes to vinceliuice and the Fluent contributors.

---

Bản này là bản sao của CaramOS từ bộ icon Fluent của vinceliuice (GPL-3.0). Nhánh `caramos` gỡ các logo nút
Start, để CaramOS dùng cho kiểu giao diện giống Windows.
