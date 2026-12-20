# freefare-sys

[![Crates.io](https://img.shields.io/crates/v/freefare-sys.svg?maxAge=2592000)](https://crates.io/crates/freefare-sys)
[![Docs.rs](https://docs.rs/freefare-sys/badge.svg)](https://docs.rs/freefare-sys)

Raw Rust FFI bindings to the public [libfreefare](https://github.com/nfc-tools/libfreefare) C API.
For a higher-level API that manages tag and key lifetimes, use [freefare](https://crates.io/crates/freefare).

## Installation

Install the native libraries for your platform.

- macOS: `brew install libfreefare libnfc`
- Debian/Ubuntu: `sudo apt install libfreefare-dev libnfc-dev`

Add these dependencies to `Cargo.toml`. The example uses `nfc-sys` to open the
reader and `libc` to release the UID string.

```toml
[dependencies]
freefare-sys = "1"
nfc-sys = "1"
libc = "0.2"
```

If the linker cannot find the libraries, set `LIBFREEFARE_LIB_DIR` and
`LIBNFC_LIB_DIR` to their respective library directories. The legacy
`LIBFREEFARE_PATH` variable is also supported.

## Read a tag UID

Connect an NFC reader and hold a tag near it. This example opens the default
reader and prints the UID of the first tag detected.

```rust,no_run
use std::ffi::CStr;
use std::ptr;

unsafe {
    let mut context = ptr::null_mut();
    nfc_sys::nfc_init(&mut context);
    assert!(!context.is_null(), "Failed to initialise libnfc");

    let device = nfc_sys::nfc_open(context, ptr::null());
    if !device.is_null() {
        let tags = freefare_sys::freefare_get_tags(device);
        if !tags.is_null() {
            let tag = *tags;
            if !tag.is_null() {
                let uid = freefare_sys::freefare_get_tag_uid(tag);
                if !uid.is_null() {
                    println!("Tag UID: {}", CStr::from_ptr(uid).to_string_lossy());
                    libc::free(uid.cast());
                }
            }

            // Even an empty list must be freed.
            freefare_sys::freefare_free_tags(tags);
        }
        nfc_sys::nfc_close(device);
    }
    nfc_sys::nfc_exit(context);
}
```

## Safety and compatibility

Callers are responsible for pointer validity and native memory management.
`freefare_free_tags` releases the list and every tag in it. Do not free those
tags separately or use them after releasing the list.

The bindings were checked against the libfreefare 0.4.0 headers on macOS.
When using another version, check that its C API and data layouts match
the [Rust declarations](https://docs.rs/freefare-sys).

## License

MIT
