# Maintainer: MicLeh <micleh at proton dot me>

pkgname=typst-ide
pkgver=1.2.7
pkgrel=1
pkgdesc='A modern Typst editor, with an intuitive writing experience'
arch=('x86_64')
url='https://github.com/gnoooo/typst-ide'
license=('GPL-3.0-only')

depends=(
  'cairo'
  'desktop-file-utils'
  'gdk-pixbuf2'
  'glib2'
  'gtk3'
  'hicolor-icon-theme'
  'libsoup3'
  'pango'
  'webkit2gtk-4.1'
)
makedepends=(
  'cargo'
  'nodejs'
  'npm'
  'pkg-config'
)
options=('!strip')

source=("${url}/archive/v${pkgver}.tar.gz"
        "typst-ide.desktop")
sha256sums=('85e1020ed8051be58ee552d6ddcd69d8c080a3fcfe8598b885c50aa0d907bdad'
            '7ec1d69c04771e07bfe10a7eac7ddca1083806b9a6c157d030c0e22348e6ac40')

build() {
  cd "${srcdir}/${pkgname}-${pkgver}"

  export CARGO_HOME="${srcdir}/cargo-home"

  cd frontend
  npm ci
  npm run build
  cd ..

  # Remove -flto from CFLAGS to prevent GCC LTO objects (incompatible with Rust LLVM LTO)
  export CFLAGS="${CFLAGS/-flto=auto/}"
  export RUSTFLAGS="${RUSTFLAGS} -C link-arg=-Wl,--no-as-needed -C link-arg=-fuse-ld=bfd"

  cargo build --release -p app
}

package() {
  cd "${srcdir}/${pkgname}-${pkgver}"

  install -Dm755 'target/release/app' "${pkgdir}/usr/bin/${pkgname}"
  install -Dm644 "${srcdir}/typst-ide.desktop" "${pkgdir}/usr/share/applications/${pkgname}.desktop"
  install -Dm644 'crates/app/icons/32x32.png' "${pkgdir}/usr/share/icons/hicolor/32x32/apps/${pkgname}.png"
  install -Dm644 'crates/app/icons/128x128.png' "${pkgdir}/usr/share/icons/hicolor/128x128/apps/${pkgname}.png"
  install -Dm644 'crates/app/icons/128x128@2x.png' "${pkgdir}/usr/share/icons/hicolor/256x256/apps/${pkgname}.png"
}
