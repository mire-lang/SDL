# sdl — SDL2 + SDL3 bindings for Mire

Version **1.3.2** — [CHANGELOG](CHANGELOG.md)

SDL bindings for the Mire language ecosystem. Exposes both SDL3 and SDL2
C APIs for video, rendering, audio, events, clipboard, timer, and a set of
headless-safe system modules (version, power, filesystem, keyboard, mouse,
messagebox, system, misc, cpuinfo).

Load with `load sdl::sdl3` or `load sdl::sdl2`.

---

## sdl3

SDL3 bindings (FFI to `libSDL3.so.0`). All success-returning functions
use `:bool` (`_Bool` in C).

### sdl3::mod — Core init / quit / error / delay / hints

| Function | Returns | Description |
|----------|---------|-------------|
| `init(flags)` | `bool` | Initialize SDL subsystems |
| `init::video()` | `bool` | Initialize video subsystem |
| `quit()` | — | Shut down SDL |
| `get::error()` | `str` | Last SDL error message |
| `delay(ms)` | — | Sleep for ms |
| `get::ticks()` | `i64` | Milliseconds since SDL init |
| `get::ticks::ns()` | `i64` | Nanoseconds since SDL init |
| `set::hint(name, value)` | `bool` | Set a hint |
| `get::hint(name)` | `str` | Get a hint value |

### sdl3::conv — i64-handle runtime helpers

SDL takes pointer values as integers. These wrappers keep that convention at
the binding edge and call `mire::aux::pal` internally, so a program that loads
both `sdl` and `mire` no longer collides on `rt_alloc_raw`/`rt_read_*`.

| Function | Returns | Description |
|----------|---------|-------------|
| `alloc::raw(size)` | `i64` | Allocate `size` bytes, as a handle |
| `free::raw(ptr)` | — | Release a handle from `alloc::raw` |
| `read::u8/u16/u32/u64(ptr)` | `i64` | Read an unsigned value at `ptr` |
| `write::u8/u16/u32/u64(ptr, value)` | — | Write an unsigned value at `ptr` |

### sdl3::events — Event polling and type constants

| Function | Returns | Description |
|----------|---------|-------------|
| `poll::event(buf)` | `bool` | Poll next event |
| `wait::event(buf)` | `bool` | Wait for next event |
| `wait::event::timeout(buf, ms)` | `bool` | Wait with timeout |
| `push::event(buf)` | `bool` | Push event onto queue |
| `flush::event(t)` | — | Flush events of type |
| `flush::events(min, max)` | — | Flush range of event types |
| `event::kind(buf)` | `i64` | Read event type from buffer |
| `window::event::data1(buf)` | `i64` | Read window event subtype |

Constants: `event::type::quit`, `event::type::window::event`, `event::type::key::down`,
`event::type::key::up`, `event::type::text::input`, `event::type::mouse::motion`,
`event::type::mouse::button::down`, `event::type::mouse::button::up`,
`event::type::mouse::wheel`, `event::type::finger::down`, `event::type::finger::up`,
`event::type::finger::motion`, `event::type::clipboard::update`,
`event::type::drop::file`, `event::type::drop::text`,
`event::type::audio::device::added`, `event::type::audio::device::removed`,
`event::type::render::device::reset`, `event::type::user::event`.

Window event sub-types: `window::event::shown` (1) through
`window::event::destroyed` (22), plus `window::event::enter::fullscreen` (20)
and `window::event::leave::fullscreen` (21).

### sdl3::video — Window management and display queries

| Function | Returns | Description |
|----------|---------|-------------|
| `create::window(title, w, h)` | `i64` | Create a window |
| `create::window::flags(title, w, h, flags)` | `i64` | Create with flags |
| `destroy::window(win)` | — | Destroy window |
| `set::window::title(win, title)` | `bool` | Set title |
| `get::window::title(win)` | `str` | Get title |
| `set::window::size(win, w, h)` | `bool` | Set size |
| `get::window::size(win, w, h)` | `bool` | Get size |
| `set::window::pos(win, x, y)` | `bool` | Set position |
| `get::window::pos(win, x, y)` | `bool` | Get position |
| `show::window(win)` | `bool` | Show window |
| `hide::window(win)` | `bool` | Hide window |
| `maximize::window(win)` | `bool` | Maximize |
| `minimize::window(win)` | `bool` | Minimize |
| `restore::window(win)` | `bool` | Restore |
| `raise::window(win)` | `bool` | Raise to top |
| `set::fullscreen(win, fs)` | `bool` | Toggle fullscreen |
| `get::window::flags(win)` | `i64` | Current flags |
| `get::window::id(win)` | `i64` | Window ID |
| `get::window::from::id(id)` | `i64` | Window from ID |
| `get::pixel::density(win)` | `f64` | Pixel density |
| `get::display::scale(win)` | `f64` | Display scale factor |
| `get::display::count()` | `i64` | Number of displays |
| `get::primary::display()` | `i64` | Primary display ID |
| `get::display::name(id)` | `str` | Display name |
| `get::display::bounds(id, rect_ptr)` | `bool` | Display bounds |
| `get::display::usable::bounds(id, rect_ptr)` | `bool` | Usable bounds |
| `get::display::for::window(win)` | `i64` | Display for window |

Window flag constants: `window::flag::fullscreen`, `window::flag::opengl`,
`window::flag::hidden`, `window::flag::borderless`, `window::flag::resizable`,
`window::flag::minimized`, `window::flag::maximized`,
`window::flag::mouse::grabbed`, `window::flag::input::focus`,
`window::flag::mouse::focus`, `window::flag::always::on::top`,
`window::flag::utility`, `window::flag::tooltip`, `window::flag::popup::menu`,
`window::flag::vulkan`, `window::flag::transparent`,
`window::flag::high::pi::display`.

### sdl3::render — Rendering and textures

| Function | Returns | Description |
|----------|---------|-------------|
| `create::renderer(win)` | `i64` | Create renderer |
| `destroy::renderer(rend)` | — | Destroy renderer |
| `get::renderer::name(rend)` | `str` | Renderer name |
| `set::draw::color(rend, r, g, b, a)` | `bool` | Set draw color |
| `get::draw::color(rend, r, g, b, a)` | `bool` | Get draw color |
| `clear(rend)` | `bool` | Clear with draw color |
| `present(rend)` | `bool` | Present back buffer |
| `fill::screen(rend, r, g, b)` | `bool` | Fill screen with color |
| `create::texture(rend, fmt, access, w, h)` | `i64` | Create texture |
| `destroy::texture(tex)` | — | Destroy texture |
| `update::texture(tex, rect, pixels, pitch)` | `bool` | Update pixel data |
| `render::texture(rend, tex, src, dst)` | `bool` | Render texture |
| `fill::rect(rend, rect_ptr)` | `bool` | Fill rectangle |
| `draw::rect(rend, rect_ptr)` | `bool` | Draw rectangle outline |
| `draw::line(rend, x1, y1, x2, y2)` | `bool` | Draw line (f64 coords) |
| `draw::point(rend, x, y)` | `bool` | Draw point (f64 coords) |
| `set::viewport(rend, rect_ptr)` | `bool` | Set viewport |
| `get::viewport(rend, rect_ptr)` | `bool` | Get viewport |
| `viewport::set(rend)` | `bool` | Check if viewport set |
| `set::clip::rect(rend, rect_ptr)` | `bool` | Set clip rectangle |
| `get::clip::rect(rend, rect_ptr)` | `bool` | Get clip rectangle |
| `set::logical::presentation(rend, w, h, mode)` | `bool` | Set logical presentation |
| `get::logical::presentation(rend, w, h, mode)` | `bool` | Get logical presentation |
| `set::scale(rend, sx, sy)` | `bool` | Set scale |
| `get::scale(rend, sx, sy)` | `bool` | Get scale |
| `set::blend::mode(rend, mode)` | `bool` | Set blend mode |
| `get::blend::mode(rend, mode)` | `bool` | Get blend mode |
| `get::output::size(rend, w, h)` | `bool` | Output size |
| `get::current::output::size(rend, w, h)` | `bool` | Current output size |
| `set::render::target(rend, tex)` | `bool` | Set render target |
| `get::render::target(rend)` | `i64` | Get render target |

Constants: `texture::access::static`, `texture::access::streaming`,
`texture::access::target`, `pixel::format::rgba8888`, `pixel::format::bgra8888`,
`pixel::format::rgb24`, `pixel::format::bgr24`, `blend::mode::none`,
`blend::mode::blend`, `blend::mode::add`, `blend::mode::mod`, `blend::mode::mul`,
`logical::presentation::disabled`, `logical::presentation::stretch`,
`logical::presentation::letterbox`, `logical::presentation::overscan`,
`logical::presentation::integer::scale`.

### sdl3::audio — Audio playback and recording

| Function | Returns | Description |
|----------|---------|-------------|
| `get::playback::devices(count)` | `i64` | List playback devices |
| `get::recording::devices(count)` | `i64` | List recording devices |
| `get::device::name(devid)` | `str` | Device name |
| `open::device(devid, spec_ptr)` | `i64` | Open audio device |
| `close::device(devid)` | — | Close device |
| `pause::device(devid)` | `bool` | Pause playback |
| `resume::device(devid)` | `bool` | Resume playback |
| `device::paused(devid)` | `bool` | Check if paused |
| `mix::audio(dst, src, format, len, volume)` | `bool` | Mix audio buffers |
| `get::device::format(devid, spec_ptr, frames)` | `bool` | Get format |
| `set::device::gain(devid, gain)` | `bool` | Set gain |
| `get::device::gain(devid)` | `f64` | Get gain |

Constants: `audio::device::default::playback` (-1), `audio::device::default::recording` (-2).

### sdl3::clipboard — Clipboard and primary selection

| Function | Returns | Description |
|----------|---------|-------------|
| `set::clipboard::text(text)` | `bool` | Set clipboard |
| `get::clipboard::text()` | `str` | Get clipboard |
| `has::clipboard::text()` | `bool` | Check clipboard |
| `set::primary::selection(text)` | `bool` | Set primary selection |
| `get::primary::selection()` | `str` | Get primary selection |
| `has::primary::selection()` | `bool` | Check primary selection |

### sdl3::timer — High-resolution timing

| Function | Returns | Description |
|----------|---------|-------------|
| `get::ticks()` | `i64` | Milliseconds since init |
| `get::ticks::ns()` | `i64` | Nanoseconds since init |
| `delay(ms)` | — | Sleep ms |
| `delay::ns(ns)` | `bool` | Sleep ns |
| `delay::precise(ns)` | — | Precise sleep ns |
| `performance::counter()` | `i64` | Performance counter |
| `performance::frequency()` | `i64` | Performance frequency |

### sdl3::version — Version info

| Function | Returns | Description |
|----------|---------|-------------|
| `get::version()` | `i64` | Encoded `major*1000000 + minor*1000 + patch` |
| `get::revision()` | `str` | Git revision string |
| `major(v)` | `i64` | Major component of an encoded version |
| `minor(v)` | `i64` | Minor component |
| `patch(v)` | `i64` | Patch component |

### sdl3::power — Power state

| Function | Returns | Description |
|----------|---------|-------------|
| `get::power::info(seconds, percent)` | `i64` | Power state (out params nullable) |

Constants: `state::unknown` (0), `state::on::battery` (1), `state::no::battery` (2),
`state::charging` (3), `state::charged` (4).

### sdl3::filesystem — Path helpers and FS operations

| Function | Returns | Description |
|----------|---------|-------------|
| `get::base::path()` | `str` | Executable base path |
| `get::pref::path(org, app)` | `str` | Per-app preference directory |
| `get::current::directory()` | `str` | CWD |
| `get::user::folder(folder)` | `str` | XDG user folder |
| `create::directory(path)` | `bool` | Create directory |
| `remove::path(path)` | `bool` | Remove file/dir |
| `rename::path(old, new)` | `bool` | Rename |
| `copy::file(old, new)` | `bool` | Copy file |

Constants: `folder::home` (0) through `folder::screenshots` (8).

### sdl3::keyboard — Keyboard and keycodes

| Function | Returns | Description |
|----------|---------|-------------|
| `has::keyboard()` | `bool` | Keyboard present |
| `get::keyboard::count()` | `i64` | Number of keyboards |
| `get::keyboard::name(id)` | `str` | Keyboard name |
| `get::mod::state()` | `i64` | Current modifier mask |
| `set::mod::state(state)` | — | Set modifiers |
| `key::from::scancode(scancode, modstate, key_event)` | `i64` | Keycode from scancode |
| `scancode::from::key(key)` | `i64` | Scancode from keycode |
| `get::scancode::name(scancode)` | `str` | Scancode name |
| `get::scancode::from::name(name)` | `i64` | Scancode from name |
| `get::key::name(key)` | `str` | Key name |
| `get::key::from::name(name)` | `i64` | Keycode from name |

Constants: `mod::none`, `mod::left::shift`, `mod::right::shift`, `mod::left::ctrl`,
`mod::right::ctrl`, `mod::left::alt`, `mod::right::alt`, `mod::shift`, `mod::ctrl`,
`mod::alt`.

### sdl3::mouse — Mouse state

| Function | Returns | Description |
|----------|---------|-------------|
| `has::mouse()` | `bool` | Mouse present |
| `get::mouse::count()` | `i64` | Number of mice |
| `get::mouse::name(id)` | `str` | Mouse name |
| `get::mouse::state(x, y)` | `i64` | Button mask (out params nullable) |
| `get::global::mouse::state(x, y)` | `i64` | Global position/buttons |
| `warp::mouse::in::window(win, x, y)` | — | Warp in window |
| `warp::mouse::global(x, y)` | `bool` | Warp globally |
| `capture::mouse(enabled)` | `bool` | Capture/relinquish |

Constants: `button::left` (1), `button::middle` (2), `button::right` (4),
`button::x1` (8), `button::x2` (16).

### sdl3::messagebox — Message boxes

| Function | Returns | Description |
|----------|---------|-------------|
| `show::simple::message::box(flags, title, message)` | `bool` | Simple message box |

Constants: `flag::error`, `flag::warning`, `flag::information`,
`flag::buttons::left::to::right`, `flag::buttons::right::to::left`,
`flag::button::returnkey::default`, `flag::button::escapekey::default`.

### sdl3::system — Platform info

| Function | Returns | Description |
|----------|---------|-------------|
| `get::platform()` | `str` | Platform name (e.g. "Linux") |
| `set::linux::thread::priority(thread_id, priority)` | `bool` | Linux thread priority |

### sdl3::misc — Misc utilities

| Function | Returns | Description |
|----------|---------|-------------|
| `open::url(url)` | `bool` | Open URL in browser |

### sdl3::cpuinfo — CPU features

| Function | Returns | Description |
|----------|---------|-------------|
| `get::num::logical::cpu::cores()` | `i64` | Logical cores |
| `get::num::system::ram()` | `i64` | RAM in MB |
| `get::cpu::cache::line::size()` | `i64` | Cache line size |
| `get::system::page::size()` | `i64` | Page size |
| `has::mmx()` / `has::sse()` / `has::sse2()` / `has::sse3()` / `has::sse41()` / `has::sse42()` | `bool` | SIMD features |
| `has::avx()` / `has::avx2()` / `has::avx512f()` / `has::neon()` | `bool` | SIMD features |

---

## sdl2

SDL2 bindings (FFI to `libSDL2-2.0.so.0`). Success-returning functions
use `:i64` (0 = success, negative = error), matching SDL2's C `int` return.

### sdl2::mod — Core init / quit / error / delay / hints

| Function | Returns | Description |
|----------|---------|-------------|
| `init(flags)` | `i64` | Initialize subsystems |
| `init::video()` | `i64` | Initialize video |
| `quit()` | — | Shut down SDL |
| `get::error()` | `str` | Last error |
| `delay(ms)` | — | Sleep ms |
| `get::ticks()` | `i64` | Milliseconds since init |
| `set::hint(name, value)` | `bool` | Set hint |
| `get::hint(name)` | `str` | Get hint |

### sdl2::conv — i64-handle runtime helpers

Same surface as `sdl3::conv`: `alloc::raw`, `free::raw`, `read::u8/u16/u32/u64`
and `write::u8/u16/u32/u64`, all taking and returning `i64` handles.

### sdl2::events — Event polling

| Function | Returns | Description |
|----------|---------|-------------|
| `poll::event(buf)` | `i64` | Poll next event |
| `wait::event(buf)` | `i64` | Wait for event |
| `wait::event::timeout(buf, ms)` | `i64` | Wait with timeout |
| `push::event(buf)` | `i64` | Push event |
| `flush::event(t)` | — | Flush type |
| `flush::events(min, max)` | — | Flush range |

Constants: `event::type::quit`, `event::type::window::event`, `event::type::key::down`,
`event::type::key::up`, `event::type::text::input`, `event::type::mouse::motion`,
`event::type::mouse::button::down`, `event::type::mouse::button::up`,
`event::type::mouse::wheel`, `event::type::clipboard::update`,
`event::type::drop::file`, `event::type::drop::text`,
`event::type::audio::device::added`, `event::type::audio::device::removed`,
`event::type::user::event`.

Window event sub-types: `window::event::shown` (1) through
`window::event::hit::test` (15), `window::event::iccp::changed` (16),
`window::event::display::changed` (17).

### sdl2::video — Window management

| Function | Returns | Description |
|----------|---------|-------------|
| `create::window(title, w, h)` | `i64` | Create window |
| `create::window::full(title, x, y, w, h, flags)` | `i64` | Create with position + flags |
| `destroy::window(win)` | — | Destroy window |
| `set::window::title(win, title)` | — | Set title |
| `get::window::title(win)` | `str` | Get title |
| `set::window::size(win, w, h)` | — | Set size |
| `get::window::size(win, w_ptr, h_ptr)` | — | Get size |
| `set::window::pos(win, x, y)` | — | Set position |
| `get::window::pos(win, x_ptr, y_ptr)` | — | Get position |
| `show::window(win)` | — | Show |
| `hide::window(win)` | — | Hide |
| `maximize::window(win)` | — | Maximize |
| `minimize::window(win)` | — | Minimize |
| `restore::window(win)` | — | Restore |
| `raise::window(win)` | — | Raise |
| `set::fullscreen(win, flags)` | `i64` | Set fullscreen mode |
| `get::window::flags(win)` | `i64` | Current flags |
| `get::window::id(win)` | `i64` | Window ID |
| `get::window::from::id(id)` | `i64` | Window from ID |
| `get::num::displays()` | `i64` | Display count |
| `get::display::name(idx)` | `str` | Display name |
| `get::display::bounds(idx, rect_ptr)` | `i64` | Display bounds |
| `get::display::usable::bounds(idx, rect_ptr)` | `i64` | Usable bounds |
| `get::desktop::display::mode(idx, mode_ptr)` | `i64` | Desktop mode |
| `get::current::display::mode(idx, mode_ptr)` | `i64` | Current mode |

### sdl2::render — Rendering

| Function | Returns | Description |
|----------|---------|-------------|
| `create::renderer(win, driver, flags)` | `i64` | Create renderer |
| `create::default::renderer(win)` | `i64` | Create default renderer |
| `destroy::renderer(rend)` | — | Destroy |
| `get::renderer::info(rend, info_ptr)` | `i64` | Renderer info |
| `get::num::render::drivers()` | `i64` | Driver count |
| `set::draw::color(rend, r, g, b, a)` | `i64` | Set draw color |
| `get::draw::color(rend, r, g, b, a)` | `i64` | Get draw color |
| `clear(rend)` | `i64` | Clear |
| `present(rend)` | `i64` | Present |
| `fill::screen(rend, r, g, b)` | `bool` | Fill screen with color |
| `create::texture(rend, fmt, access, w, h)` | `i64` | Create texture |
| `destroy::texture(tex)` | — | Destroy texture |
| `update::texture(tex, rect, pixels, pitch)` | `i64` | Update pixels |
| `render::copy(rend, tex, src, dst)` | `i64` | Copy texture |
| `render::copy::ex(rend, tex, src, dst, angle, center, flip)` | `i64` | Copy with transform |
| `fill::rect(rend, rect_ptr)` | `i64` | Fill rectangle |
| `draw::rect(rend, rect_ptr)` | `i64` | Draw outline |
| `draw::line(rend, x1, y1, x2, y2)` | `i64` | Draw line (i64 coords) |
| `draw::point(rend, x, y)` | `i64` | Draw point (i64 coords) |
| `set::viewport(rend, rect_ptr)` | `i64` | Set viewport |
| `get::viewport(rend, rect_ptr)` | — | Get viewport |
| `set::clip::rect(rend, rect_ptr)` | `i64` | Set clip |
| `get::clip::rect(rend, rect_ptr)` | — | Get clip |
| `set::logical::size(rend, w, h)` | `i64` | Set logical size |
| `get::logical::size(rend, w, h)` | — | Get logical size |
| `set::scale(rend, sx, sy)` | `i64` | Set scale |
| `get::scale(rend, sx, sy)` | — | Get scale |
| `set::blend::mode(rend, mode)` | `i64` | Set blend mode |
| `get::blend::mode(rend, mode)` | `i64` | Get blend mode |
| `get::output::size(rend, w, h)` | `i64` | Output size |
| `set::render::target(rend, tex)` | `i64` | Set target |
| `get::render::target(rend)` | `i64` | Get target |

### sdl2::audio — Audio playback

| Function | Returns | Description |
|----------|---------|-------------|
| `get::num::audio::devices(capture)` | `i64` | Device count |
| `get::audio::device::name(idx, capture)` | `str` | Device name |
| `open::device(device, capture, desired, obtained, allowed)` | `i64` | Open device |
| `close::device(devid)` | — | Close |
| `pause::device(devid, pause)` | — | Pause/resume |
| `queue::audio(devid, data, len)` | `i64` | Queue audio |
| `get::queued::audio::size(devid)` | `i64` | Queued bytes |
| `clear::queued::audio(devid)` | — | Clear queue |
| `mix::audio::format(dst, src, format, len, volume)` | — | Mix audio |
| `get::audio::driver(idx)` | `str` | Driver name |
| `get::current::audio::driver()` | `str` | Current driver |
| `get::audio::device::spec(idx, capture, spec_ptr)` | `i64` | Device spec |

### sdl2::clipboard

| Function | Returns | Description |
|----------|---------|-------------|
| `set::clipboard::text(text)` | `i64` | Set clipboard |
| `get::clipboard::text()` | `str` | Get clipboard |
| `has::clipboard::text()` | `i64` | Check clipboard |

### sdl2::timer

| Function | Returns | Description |
|----------|---------|-------------|
| `get::ticks()` | `i64` | Milliseconds |
| `get::ticks64()` | `i64` | 64-bit ms |
| `delay(ms)` | — | Sleep ms |
| `performance::counter()` | `i64` | Counter |
| `performance::frequency()` | `i64` | Frequency |

### sdl2::version — Version info

| Function | Returns | Description |
|----------|---------|-------------|
| `get::revision()` | `str` | Git revision string |

### sdl2::power — Power state

| Function | Returns | Description |
|----------|---------|-------------|
| `get::power::info(seconds, percent)` | `i64` | Power state |

Constants: `state::unknown` (0), `state::on::battery` (1), `state::no::battery` (2),
`state::charging` (3), `state::charged` (4).

### sdl2::filesystem — Path helpers

| Function | Returns | Description |
|----------|---------|-------------|
| `get::base::path()` | `str` | Executable base path |
| `get::pref::path(org, app)` | `str` | Per-app preference directory |

### sdl2::keyboard — Keyboard and keycodes

| Function | Returns | Description |
|----------|---------|-------------|
| `get::mod::state()` | `i64` | Current modifier mask |
| `set::mod::state(state)` | — | Set modifiers |
| `key::from::scancode(scancode)` | `i64` | Keycode from scancode |
| `scancode::from::key(key)` | `i64` | Scancode from keycode |
| `get::scancode::name(scancode)` | `str` | Scancode name |
| `get::scancode::from::name(name)` | `i64` | Scancode from name |
| `get::key::name(key)` | `str` | Key name |
| `get::key::from::name(name)` | `i64` | Keycode from name |

Constants: `mod::none`, `mod::left::shift`, `mod::right::shift`, `mod::left::ctrl`,
`mod::right::ctrl`, `mod::left::alt`, `mod::right::alt`, `mod::shift`, `mod::ctrl`,
`mod::alt`.

### sdl2::mouse — Mouse state

| Function | Returns | Description |
|----------|---------|-------------|
| `get::mouse::state(x, y)` | `i64` | Button mask |
| `get::global::mouse::state(x, y)` | `i64` | Global position/buttons |
| `warp::mouse::in::window(win, x, y)` | — | Warp in window |
| `warp::mouse::global(x, y)` | `i64` | Warp globally |
| `set::relative::mouse::mode(enabled)` | `i64` | Relative mode |
| `get::relative::mouse::mode()` | `i64` | Check relative mode |
| `capture::mouse(enabled)` | `i64` | Capture/relinquish |

Constants: `button::left` (1), `button::middle` (2), `button::right` (4),
`button::x1` (8), `button::x2` (16).

### sdl2::messagebox — Message boxes

| Function | Returns | Description |
|----------|---------|-------------|
| `show::simple::message::box(flags, title, message)` | `i64` | Simple message box |

Constants: `flag::error`, `flag::warning`, `flag::information`.

### sdl2::system — Platform info

| Function | Returns | Description |
|----------|---------|-------------|
| `get::platform()` | `str` | Platform name |
| `set::linux::thread::priority(thread_id, priority)` | `i64` | Linux thread priority |

### sdl2::misc — Misc utilities

| Function | Returns | Description |
|----------|---------|-------------|
| `open::url(url)` | `i64` | Open URL in browser |

### sdl2::cpuinfo — CPU features

| Function | Returns | Description |
|----------|---------|-------------|
| `get::cpu::count()` | `i64` | Logical cores |
| `get::num::system::ram()` | `i64` | RAM in MB |
| `get::cpu::cache::line::size()` | `i64` | Cache line size |
| `has::mmx()` / `has::sse()` / `has::sse2()` / `has::sse3()` / `has::sse41()` / `has::sse42()` | `i64` | SIMD features |
| `has::avx()` / `has::avx2()` / `has::avx512f()` / `has::neon()` | `i64` | SIMD features |

---

## Status

The package reports what it offers:

```mire
load sdl
use dasu(sdl::status())
```

```
Library: sdl
Version: 1.3.2
Entry points:
  sdl3::video::create::window         create a window
  sdl3::render::create::renderer      create a renderer for a window
  ...
```

`sdl::version()` returns the version on its own.

## Quick start

```mire
load kioto
load sdl::sdl3

pub fn main: () {
 if !sdl3::init::video() {
 log::error("SDL3 init failed: " + sdl3::get::error())
 return
 }

 set win = sdl3::create::window("Hello Mire" 640 480)
 set rend = sdl3::create::renderer(win)

 sdl3::fill::screen(rend 50 100 200) # first buffer commit
 sdl3::delay(3000)

 sdl3::destroy::renderer(rend)
 sdl3::destroy::window(win)
 sdl3::quit()
}
```

## Key differences: SDL3 vs SDL2

| Aspect | SDL3 | SDL2 |
|--------|------|------|
| Return type | `:bool` (`_Bool` in C) | `:i64` (`int` in C: 0 = success) |
| Texture render | `render::texture` | `render::copy` / `render::copy::ex` |
| Line/Point | `f64` coordinates | `i64` coordinates |
| CreateWindow | `(title, w, h)` | `(title, x, y, w, h, flags)` or `(title, w, h)` |
| Fullscreen | `set::fullscreen(win, bool)` | `set::fullscreen(win, flags)` |
| Show/Hide window | returns `:bool` | returns `void` |
| Clipboard primary | available | not available |
| Timer ns | `get::ticks::ns`, `delay::ns`, `delay::precise` | no ns variants |
| Logical presentation | `set::logical::presentation` | `set::logical::size` |
| Display model | display IDs (`get::primary::display`) | index-based (`get::num::displays`) |
| Audio | simplified `open::device(devid, spec)` | `open::device(device, capture, spec)` |
| Version encoding | `major*1000000 + minor*1000 + patch` | `major*1000 + minor*100 + patch` |
| Renderer name | `get::renderer::name` | via `get::renderer::info` struct |
| Pixel density | `get::pixel::density` | not available |
| FS ops | `create::directory`/`remove::path`/`rename::path`/`copy::file`/`get::current::directory` | base/pref paths only |

## Struct Helpers

SDL uses C structs like `SDL_Rect`, `SDL_FRect`, `SDL_Point`, `SDL_FPoint`,
and `SDL_Color` for many rendering functions. Since Mire passes these as raw
`i64` pointers, helper functions are provided to allocate, populate, and
manipulate these structs safely.

### sdl3::structs — Struct allocation and accessors

| Function | Returns | Description |
|----------|---------|-------------|
| `create::rect(x, y, w, h)` | `i64` | Allocate `SDL_Rect` (16 bytes) |
| `create::frect(x, y, w, h)` | `i64` | Allocate `SDL_FRect` (16 bytes, f32 fields) |
| `create::point(x, y)` | `i64` | Allocate `SDL_Point` (8 bytes) |
| `create::fpoint(x, y)` | `i64` | Allocate `SDL_FPoint` (8 bytes, f32 fields) |
| `create::color(r, g, b, a)` | `i64` | Allocate `SDL_Color` (4 bytes) |
| `destroy(ptr)` | — | Free a struct (NULL-safe) |
| `rect::get::x/y/w/h(ptr)` | `i64` | Read rect fields |
| `rect::set::x/y/w/h(ptr, val)` | — | Write rect fields |
| `frect::get::x/y/w/h(ptr)` | `f64` | Read frect fields |
| `frect::set::x/y/w/h(ptr, val)` | — | Write frect fields |
| `point::get::x/y(ptr)` | `i64` | Read point fields |
| `point::set::x/y(ptr, val)` | — | Write point fields |
| `fpoint::get::x/y(ptr)` | `f64` | Read fpoint fields |
| `fpoint::set::x/y(ptr, val)` | — | Write fpoint fields |
| `color::get::r/g/b/a(ptr)` | `i64` | Read color fields |
| `color::set::r/g/b/a(ptr, val)` | — | Write color fields |

### sdl3::render — Color and rect convenience helpers

| Function | Returns | Description |
|----------|---------|-------------|
| `color::white()` | `i64` | Pre-built white color struct |
| `color::red()` / `color::green()` / `color::blue()` | `i64` | Pre-built color structs |
| `color::black()` | `i64` | Pre-built opaque black color struct |
| `color::clear()` | `i64` | Pre-built transparent color struct |
| `color::destroy(ptr)` | — | Free a color struct |
| `color::get::r/g/b/a(ptr)` | `i64` | Read color fields |
| `color::set::r/g/b/a(ptr, val)` | — | Write color fields |
| `create::rect(x, y, w, h)` | `i64` | Allocate rect (also in structs::) |
| `destroy::rect(ptr)` | — | Free a rect (NULL-safe) |
| `rect::get::x/y/w/h(ptr)` | `i64` | Read rect fields |
| `rect::set::x/y/w/h(ptr, val)` | — | Write rect fields |
| `fill::rect::xywh(rend, x, y, w, h)` | `bool` | Fill rect by coordinates |
| `draw::rect::xywh(rend, x, y, w, h)` | `bool` | Draw rect outline by coordinates |
| `render::texture::xywh(rend, tex, sx, sy, sw, sh, dx, dy, dw, dh)` | `bool` | Render texture with source/dest rects by coords |
| `set::viewport::xywh(rend, x, y, w, h)` | `bool` | Set viewport by coordinates |
| `set::clip::rect::xywh(rend, x, y, w, h)` | `bool` | Set clip rect by coordinates |

### sdl2::structs — SDL2 struct helpers

Same as SDL3 but only `create::rect`/`destroy::rect`/`rect_get_*`/`rect_set_*`
and `create::point`/`point_get_*`/`point_set_*` (SDL2 uses `SDL_Rect`/`SDL_Point` only).

### sdl2::render — SDL2 render struct helpers

| Function | Returns | Description |
|----------|---------|-------------|
| `create::rect(x, y, w, h)` | `i64` | Allocate rect |
| `destroy::rect(ptr)` | — | Free a rect (NULL-safe) |
| `rect::get::x/y/w/h(ptr)` | `i64` | Read rect fields |
| `rect::set::x/y/w/h(ptr, val)` | — | Write rect fields |
| `fill::rect::xywh(rend, x, y, w, h)` | `i64` | Fill rect by coordinates |
| `draw::rect::xywh(rend, x, y, w, h)` | `i64` | Draw rect outline by coordinates |
| `render::copy::xywh(rend, tex, sx, sy, sw, sh, dx, dy, dw, dh)` | `i64` | Copy texture with rects by coords |
| `set::viewport::xywh(rend, x, y, w, h)` | `i64` | Set viewport by coordinates |
| `set::clip::rect::xywh(rend, x, y, w, h)` | `i64` | Set clip rect by coordinates |

## Headless testing

The `tests/headless.mire` (sdl3) and `tests/sdl2_headless.mire` (sdl2) files
exercise only modules that work without a display server: version, power,
filesystem, cpuinfo, keyboard name lookups, and system platform. They pass in
CI and on headless servers. Window/render/audio/event tests require a desktop
session and are kept out of the default suite.

## Design notes

- **Wayland buffer commit**: Under Wayland, `SDL_CreateWindow` creates the
 surface but the compositor only maps it after `SDL_RenderPresent` commits
 the first buffer. Always call `fill::screen` (or `clear` + `present`) before
 waiting or polling.
- **`SDL_Delay` pumps Wayland events** but does NOT attach a buffer — `sleep+present`
 loops must present first.
- **`:bool` vs `:i64` ABI**: SDL3 C API uses `_Bool` (1 byte in `al` register),
 SDL2 uses `int` (4 bytes in `eax`). Return types must match exactly for
 correct x86_64 calling convention.
- **Event buffer**: Pass an `i64` pointer (use `sdl3::conv::alloc::raw` for the
 SDL_Event struct, 128 bytes on x86_64). Read the event type with
 `conv::read::u32` and the window-event subtype with `conv::read::u8`; release
 the buffer with `conv::free::raw`. `sdl2::conv` exposes the same helpers.

## Version

**1.3.2** — See [CHANGELOG.md](CHANGELOG.md).
