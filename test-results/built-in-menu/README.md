# Built-in action menu test summary

Functional test results for the built-in notification action menu
(`add-clickable-menu`, commit `1a5cd21`), run in Ubuntu 24.04 Docker with Xvfb
(1920x1080) and headless sway.

## Results

| Test | Result |
| --- | --- |
| Strict build (`-Werror`) | PASS |
| Unit tests | PASS — 230 tests, 3062 assertions |
| Install/uninstall test | PASS |
| Valgrind | PASS — 0 errors, 0 bytes definitely lost |
| Meson build/test (both, X11-only, Wayland-only) | PASS |
| Click hit tests | PASS — 8/8 |
| Wayland layer-shell keyboard tests | PASS — 2/2 |
| Screenshots | 27 |

The menu uses the Ubuntu warm palette (`#2c001e`, `#77216f`, `#e95420`,
`#f99b11`, `#aea79f`) for the notification and button colors.

## Screenshots

### Rendering and layout

| # | Scenario | Screenshot |
| --- | --- | --- |
| 01 | `enable_menu = false` default behavior | ![01][01] |
| 02 | Two short action buttons fill the row | ![02][02] |
| 03 | Long action label ellipsized | ![03][03] |
| 04 | Five actions wrapped into two rows | ![04][04] |
| 05 | Fifteen actions at the five-row limit | ![05][05] |
| 06 | Sixteen actions exceed `menu_max_rows` | ![06][06] |
| 07 | Progress bar together with action menu | ![07][07] |
| 08 | Icon on top with action menu | ![08][08] |
| 09 | Icon on the left with action menu | ![09][09] |
| 10 | Two stacked notifications with menus | ![10][10] |
| 16 | Single action fills the row width | ![16][16] |
| 17 | No button frame (`menu_frame_width = 0`) | ![17][17] |
| 18 | Two columns (`menu_max_per_row = 2`) | ![18][18] |
| 19 | Notification without actions | ![19][19] |
| 20 | Low urgency colors | ![20][20] |

### Colors, HiDPI, and edge cases

| # | Scenario | Screenshot |
| --- | --- | --- |
| 11 | Custom button background, text and frame colors | ![11][11] |
| 12 | `foreground` / `frame` enum color values | ![12][12] |
| 13 | Rounded corners and thicker frame | ![13][13] |
| 14 | Proportional font and Unicode/CJK labels | ![14][14] |
| 15 | HiDPI rendering (`scale = 2`) | ![15][15] |
| 21 | Menu hidden when it does not fit into `height.max` | ![21][21] |
| 22 | Large `corner_radius` clamped to half button height | ![22][22] |
| 23 | Transparent button background, outline-only style | ![23][23] |

### Wayland layer-shell keyboard focus

In the single-notification test, clicking focuses the notification, Right moves
focus to the second button, and Enter activates `cancel`. In the
two-notification test, only the first notification's menu owns keyboard focus.

| # | Scenario | Screenshot |
| --- | --- | --- |
| 24 | Layer-shell notification before focus click | ![24][24] |
| 25 | After focus click and Right arrow | ![25][25] |
| 26 | Two notifications, only first menu highlighted | ![26][26] |
| 27 | Two notifications after Right moves first menu focus | ![27][27] |

## Logs

Raw build, unit test, valgrind, meson, click, and layer-shell logs are in
`logs/`. Click results are in `logs/click_tests.txt`; layer-shell results are
in `logs/layer_shell_tests.txt`.

[01]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/01_enable_menu_false.png
[02]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/02_two_actions.png
[03]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/03_three_actions_long_ellipsis.png
[04]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/04_five_actions_two_rows.png
[05]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/05_fifteen_actions_five_rows.png
[06]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/06_sixteen_actions_fallback.png
[07]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/07_progress_bar_with_menu.png
[08]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/08_icon_top_with_menu.png
[09]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/09_icon_left_with_menu.png
[10]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/10_stacked_notifications.png
[11]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/11_custom_colors.png
[12]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/12_bg_foreground_fg_frame.png
[13]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/13_rounded_corners.png
[14]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/14_proportional_font_unicode.png
[15]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/15_scale_2_hidpi.png
[16]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/16_single_action_full_width.png
[17]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/17_no_frame.png
[18]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/18_max_per_row_2.png
[19]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/19_no_actions.png
[20]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/20_low_urgency.png
[21]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/21_height_limit_fallback.png
[22]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/22_corner_radius_clamped.png
[23]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/23_transparent_bg.png
[24]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/24_layer_shell_before.png
[25]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/25_layer_shell_after_right.png
[26]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/26_layer_shell_two_notifications_before.png
[27]: https://raw.githubusercontent.com/Qingwu-Li/dunst/built-in-menu-test-results/test-results/built-in-menu/screenshots/27_layer_shell_two_notifications_after_right.png
