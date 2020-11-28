Here's the mozconfig file that I'm using for testing, and fixing bugs. It's based on what the Portage ebuild generates:

```
ac_add_options --enable-application=browser # 
ac_add_options --allow-addon-sideload # Gentoo default
## ac_add_options --disable-cargo-incremental # Gentoo default
ac_add_options --disable-crashreporter # Gentoo default
ac_add_options --disable-install-strip # Gentoo default
ac_add_options --disable-strip # Gentoo default
ac_add_options --disable-updater # Gentoo default
ac_add_options --enable-official-branding # Gentoo default
ac_add_options --enable-release # Gentoo default
ac_add_options --enable-system-ffi # Gentoo default
ac_add_options --enable-system-pixman # Gentoo default
ac_add_options --host=powerpc64-unknown-linux-gnu # Gentoo default
ac_add_options --libdir=/usr/lib64 # Gentoo default
ac_add_options --prefix=/usr # Gentoo default
ac_add_options --target=powerpc64-unknown-linux-gnu # Gentoo default
ac_add_options --without-ccache # Gentoo default
ac_add_options --with-intl-api # Gentoo default
ac_add_options --with-libclang-path=/usr/lib64/llvm/11/lib64 # Gentoo default
ac_add_options --with-system-nspr # Gentoo default
ac_add_options --with-system-nss # Gentoo default
ac_add_options --with-system-png # Gentoo default
ac_add_options --with-system-zlib # Gentoo default
ac_add_options --with-toolchain-prefix=powerpc64-unknown-linux-gnu- # Gentoo default
ac_add_options --with-unsigned-addon-scopes=app,system # Gentoo default
ac_add_options --x-includes=/usr/include # Gentoo default
ac_add_options --x-libraries=/usr/lib64 # Gentoo default
ac_add_options --update-channel=release # 
ac_add_options --enable-rust-simd # 
ac_add_options --with-google-location-service-api-keyfile=/home/jhamby/Projects/Firefox/api-google.key
ac_add_options --with-google-safebrowsing-api-keyfile=/home/jhamby/Projects/Firefox/api-google.key
ac_add_options --with-system-icu # +system-icu
ac_add_options --with-system-jpeg # +system-jpeg
ac_add_options --with-system-libevent=/usr # +system-libevent
ac_add_options --with-system-libvpx # +system-libvpx
ac_add_options --with-system-webp # +system-webp
ac_add_options --enable-dbus # +dbus
ac_add_options --disable-geckodriver # -geckodriver
ac_add_options --disable-jack # -jack
ac_add_options --enable-pulseaudio # +pulseaudio
ac_add_options --disable-necko-wifi # -wifi
## XXX: ac_add_options --enable-default-toolkit=cairo-gtk3-wayland # +wayland
ac_add_options --enable-linker=gold # use gold linker for speed
ac_add_options --enable-debug # +debug
ac_add_options --enable-optimize="-O2 -mcpu=970 -maltivec"
mk_add_options XARGS=/usr/bin/xargs # Gentoo default
mk_add_options MOZ_OBJDIR=/home/jhamby/Projects/Firefox/firefox-release-debug
mk_add_options MOZ_MAKE_FLAGS="-j4"
```

I set the `--enable-optimize` flags to my liking, changed the paths, and commented out the `--enable-default-toolkit` option because I wanted the configure script to select the default, from the libraries installed on my machine. I commented out `--disable-cargo-incremental` because I will be doing incremental builds, and I removed the `--without-system-av1` line that Gentoo adds when you enable "test", because the latest Firefox configure script didn't recognize it. I also removed `--with-system-harfbuzz` and `--with-system-graphite2` for the same reason.

Gentoo normally uses the "gold" linker only when you enable LTO, which I didn't want to do, but I did want gold because the "bfd" linker uses a lot of RAM and takes many minutes to link when debugging is enabled, so I set `--enable-linker=gold` but didn't enable LTO.