pkgname=(
    mesa-demos
    mesa-utils
)
pkgbase=mesa-demos
pkgver=9.0.0
pkgrel=1
arch=('x86_64')
url="https://www.mesa3d.org/"
license=('MIT')
makedepends=(
    'freeglut'
    'glslang'
    'glu'
    'libdecor'
    'libxkbcommon-x11'
    'mesa'
    'meson'
    'vulkan-headers'
    'vulkan-loader'
    'wayland-protocols'
)
source=(https://mesa.freedesktop.org/archive/demos/${pkgbase}-${pkgver}.tar.xz
  mesa-demos-system-data.patch)
sha256sums=(3046a3d26a7b051af7ebdd257a5f23bfeb160cad6ed952329cdff1e9f1ed496b
    e4baa00ad1781934bafd74a3af2c044401d2207f1985e7994754ad2da0781de1)

prepare() {
    cd ${pkgbase}-${pkgver}

    # https://src.fedoraproject.org/rpms/mesa-demos/blob/f39/f/mesa-demos-system-data.patch
    patch -p1 -i ${srcdir}/mesa-demos-system-data.patch
}

build() {
    cd ${pkgbase}-${pkgver}

    local meson_args=(
        -D gles1=disabled
        -D osmesa=disabled
        -D with-system-data-files=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_mesa-demos() {
    pkgdesc="Mesa demos"
    depends=(
        'freeglut'
        'glibc'
        'glu'
        'libglvnd'
        'libx11'
        'libxext'
    )

    cd ${pkgbase}-${pkgver}

    ${meson_install} ${pkgdir}

    # rename binaries to avoid file conflicts with other packages
    # conflicts with identity
    mv ${pkgdir}/usr/bin/identity ${pkgdir}/usr/bin/identity-mesa

    # conflicts with haskell-tidal-link - FS#75919
    mv ${pkgdir}/usr/bin/linktest ${pkgdir}/usr/bin/linktest-mesa

    # conflicts with polyml
    mv ${pkgdir}/usr/bin/poly ${pkgdir}/usr/bin/poly-mesa

    # remove utils
    for i in glxinfo glxgears eglinfo eglgears_wayland eglgears_x11      \
             eglkms egltri_wayland egltri_x11 es2_info es2gears_wayland  \
             es2gears_x11 es2tri peglgears xeglgears xeglthreads vkgears
    do
        rm ${pkgdir}/usr/bin/${i}
    done
}

package_mesa-utils() {
    pkgdesc="Essential Mesa utilities"
    depends=(
        'glibc'
        'libdecor'
        'libdrm'
        'libglvnd'
        'libx11'
        'libxcb'
        'libxkbcommon'
        'libxkbcommon-x11'
        'vulkan-loader'
        'wayland'
    )

    cd ${pkgbase}-${pkgver}

    for i in eglinfo eglgears_wayland eglgears_x11 eglkms egltri_wayland \
             egltri_x11 peglgears xeglgears xeglthreads
    do
        install -Dm 0755 flarebird-build/src/egl/opengl/${i} -t ${pkgdir}/usr/bin/
    done

    for i in es2_info es2gears_wayland es2gears_x11 es2tri
    do
        install -Dm 0755 flarebird-build/src/egl/opengles2/${i} -t ${pkgdir}/usr/bin/
    done

    install -Dm 0755 flarebird-build/src/xdemos/{glxinfo,glxgears} -t ${pkgdir}/usr/bin/
    install -Dm 0755 flarebird-build/src/vulkan/vkgears -t ${pkgdir}/usr/bin/
}
