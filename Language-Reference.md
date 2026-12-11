# Steel Language & Standard Library Reference (`v5.2.0`)

SteelScript (`.st`) is a Rust-inspired language that compiles directly to native C binaries with built-in 2D/3D graphics, audio, input, and a 2D rigid-body physics engine.

## Quick Example: Opening a Window

```rust
func main() = {
    win_open(800, 600, "Hello SteelScript!")
    win_fps(60)

    until win_should_close() {
        draw_begin()
        clear_bg(25, 25, 35)
        draw_text("Welcome to SteelScript!", 240, 280, 28, 255, 255, 255)
        draw_fps(10, 10)
        draw_end()
    }

    win_close()
}
```

---

## 1. Functions, Variables & Control Flow

* **Entry Point:** `func main() = { ... }`
* **Functions:**
  * Block syntax: `func add(a: int, b: int) -> int = { ... }`
  * One-liner syntax: `func sq(x: int) -> int = x * x`
* **Variables & Constants:**
  * `var x = 10`
  * `var name: text = "Steel"`
  * `const PI: float = 3.14159`
* **Types:** `int`, `float`, `text`, `bool`, `void`
* **Conditionals & Loops:**
  * `if ... { } elif ... { } else { }`
  * `unless cond { }` / `until done { }`
  * `repeat 5 { }`
  * `for i in 0..10 { }` / `for i in 0..=10 { }`
  * `while cond { }`

---

## 2. Printing, Input & Terminal

| Function | Description |
| :--- | :--- |
| `say("Hello, {name}!")` / `say("Val: {}", x)` | Print formatted text with a newline |
| `print("No newline")` | Print text without a trailing newline |
| `ask("Prompt: ")` | Read user input from the terminal |
| `clear()` | Clear the terminal screen |
| `sleep(ms)` | Pause execution for `ms` milliseconds |
| `panic("msg")` | Print an error message and abort |
| `exit_code(0)` | Exit the program with a status code |

---

## 3. Strings, Files & System

* **String Manipulation:** `len(s)`, `upper(s)`, `lower(s)`, `trim(s)`, `contains(s, sub)`, `starts_with(s, p)`, `ends_with(s, suf)`, `eq(a, b)`, `index_of(s, sub)`, `join_str(a, b)`, `substr(s, st, ln)`, `char_at(s, i)`, `repeat_str(s, n)`, `replace_str(s, old, new)`
* **Type Conversion:** `to_int(s)`, `to_float(s)`, `to_text(n)`, `float_to_text(f)`
* **File I/O & Directories:** `save(p, txt)`, `append_file(p, txt)`, `load(p)`, `exists(p)`, `delete_file(p)`, `file_size(p)`, `is_dir(p)`, `make_dir(p)`, `list_dir(p)`
* **OS & Environment:** `shell(cmd)`, `env(k)`, `set_env(k, v)`, `time_sec()`, `time_ms()`, `cpu_count()`

---

## 4. Math, Vectors & Easing

* **Random & Clamping:** `rand(min, max)`, `rand_float(lo, hi)`, `clamp(v, lo, hi)`, `clamp_f(v, lo, hi)`
* **Basic & Trig Math:** `abs_i(x)`, `abs_f(x)`, `min_i(a, b)`, `max_i(a, b)`, `min_f(a, b)`, `max_f(a, b)`, `sign_i(x)`, `sign_f(x)`, `sqrt(x)`, `pow(b, e)`, `sin(x)`, `cos(x)`, `tan(x)`, `asin(x)`, `acos(x)`, `atan(x)`, `atan2(y, x)`, `floor(x)`, `ceil(x)`, `round(x)`, `fmod(a, b)`, `log(x)`, `exp(x)`, `hypot(x, y)`, `deg2rad(d)`, `rad2deg(r)`
* **Interpolation & Easing:** `lerp(a, b, t)`, `inv_lerp(a, b, v)`, `remap(v, i1, i2, o1, o2)`, `smoothstep(e0, e1, x)`, `wrap_f(v, lo, hi)`, `ease_in_quad(t)`, `ease_out_quad(t)`, `ease_in_out_quad(t)`, `ease_in_cubic(t)`, `ease_out_cubic(t)`, `ease_out_bounce(t)`
* **2D & 3D Vectors:** `dist_2d(x1,y1,x2,y2)`, `dist_3d(x1,y1,z1,x2,y2,z2)`, `angle_2d(x1,y1,x2,y2)`, `dot_2d(...)`, `cross_2d(...)`, `vec2_len(x,y)`, `vec3_len(x,y,z)`

---

## 5. Window & Display

* **Lifecycle & Timing:** `win_open(w, h, title)`, `win_close()`, `win_should_close()`, `win_ready()`, `win_fps(60)`, `get_fps()`, `win_delta()`, `win_time()`
* **Dimensions & Monitor:** `win_width()`, `win_height()`, `monitor_w()`, `monitor_h()`, `win_set_pos(x, y)`, `win_set_size(w, h)`, `win_set_title(t)`
* **Window Modes & Cursor:** `win_fullscreen()`, `win_toggle_fullscreen()`, `win_maximize()`, `win_minimize()`, `win_restore()`, `screenshot("out.png")`, `cursor_show()`, `cursor_hide()`, `cursor_hidden()`

---

## 6. 2D & 3D Graphics, Textures & Fonts

* **Frame & Background:** `draw_begin()`, `draw_end()`, `clear_bg(r, g, b)`, `draw_fps(x, y)`
* **2D Primitives:** `draw_pixel(x, y, r, g, b)`, `draw_line(x1, y1, x2, y2, r, g, b)`, `draw_line_thick(x1, y1, x2, y2, thick, r, g, b)`, `draw_rect(x, y, w, h, r, g, b)`, `draw_rect_alpha(x, y, w, h, r, g, b, a)`, `draw_rect_lines(...)`, `draw_rect_round(...)`, `draw_circle(x, y, rad, r, g, b)`, `draw_circle_alpha(...)`, `draw_circle_lines(...)`, `draw_ellipse(...)`, `draw_triangle(x1, y1, x2, y2, x3, y3, r, g, b)`, `draw_poly(x, y, sides, rad, rot, r, g, b)`
* **2D & 3D Cameras:** `cam2d_set(ox, oy, tx, ty, rot, zoom)`, `begin_2d()`, `end_2d()`, `cam3d_set(px, py, pz, tx, ty, tz, fov)`, `cam3d_update(mode)`, `begin_3d()`, `end_3d()`
* **3D Shapes:** `draw_cube(x,y,z,w,h,l,r,g,b)`, `draw_cube_wires(...)`, `draw_sphere(x,y,z,rad,r,g,b)`, `draw_sphere_wires(...)`, `draw_cylinder(x,y,z,rt,rb,h,r,g,b)`, `draw_plane(x,y,z,w,l,r,g,b)`, `draw_grid_3d(slices, spacing)`
* **Text & Textures:** `draw_text(txt, x, y, size, r, g, b)`, `measure_text(txt, size)`, `load_tex(path)`, `unload_tex(id)`, `draw_tex(id, x, y)`, `draw_tex_ex(id, x, y, rot, scale)`, `tex_w(id)`, `tex_h(id)`

---

## 7. Input & Audio

* **Keyboard:** `key_down(k)`, `key_pressed(k)`, `key_released(k)`, `key_up(k)`, `last_key()`, `last_char()`
* **Mouse:** `mouse_x()`, `mouse_y()`, `mouse_dx()`, `mouse_dy()`, `mouse_down(b)`, `mouse_pressed(b)`, `mouse_released(b)`, `mouse_wheel()`, `set_mouse_pos(x, y)`
* **Gamepad:** `gamepad_avail(pad)`, `gamepad_down(pad, btn)`, `gamepad_axis(pad, axis)`
* **Audio:** `audio_open()`, `audio_close()`, `set_master_vol(v)`, `load_sound(path)`, `play_sound(id)`, `stop_sound(id)`, `set_sound_vol(id, v)`

---

## 8. 2D Rigid-Body Physics Engine

* **World Control:** `phys_init(gx, gy)`, `phys_step(dt)`, `phys_clear()`, `phys_count()`, `phys_set_gravity(gx, gy)`, `phys_gx()`, `phys_gy()`
* **Bodies:** `phys_box(x, y, w, h, mass, bounce)`, `phys_circle(x, y, rad, mass, bounce)`, `phys_static_box(x, y, w, h)`, `phys_static_circle(x, y, rad)`, `phys_destroy(id)`, `phys_exists(id)`
* **Properties & Forces:** `phys_x(id)`, `phys_y(id)`, `phys_w(id)`, `phys_h(id)`, `phys_r(id)`, `phys_vx(id)`, `phys_vy(id)`, `phys_set_pos(id, x, y)`, `phys_set_vel(id, vx, vy)`, `phys_force(id, fx, fy)`, `phys_impulse(id, ix, iy)`, `phys_set_bounce(id, b)`, `phys_set_friction(id, f)`, `phys_set_tag(id, tag)`, `phys_tag(id)`
* **Collision Checks:** `phys_colliding(a, b)`, `hit_rects(...)`, `hit_circles(...)`, `hit_point_rect(...)`, `hit_point_circle(...)`
