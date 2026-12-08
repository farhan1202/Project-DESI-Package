# Project-DESI-Package

Kumpulan package Flutter yang telah dikustomisasi dan disesuaikan untuk kebutuhan **Project DESI**.

## Daftar Package

| Package | Versi | Deskripsi | Kustomisasi Utama |
| --- | --- | --- | --- |
| [`flutter_alice`](./flutter_alice) | `1.1.1` | HTTP Inspector untuk debugging request dan response HTTP. | Menggunakan dependency `share_plus` lokal (`../share_plus`) dan `publish_to: none`. |
| [`flutter_inappwebview`](./flutter_inappwebview/flutter_inappwebview) | `6.1.5` | Plugin WebView in-app untuk Flutter. | Menggunakan `flutter_inappwebview_ios` lokal, penyesuaian navigasi iOS agar tidak memicu Universal Links, pembaruan properti warna Android (`Color.value`), dan `publish_to: none`. |
| [`image_cropper`](./image_cropper/image_cropper) | `10.0.0` | Plugin cropping gambar untuk Android, iOS, dan Web. | Upgrade `TOCropViewController` ke `2.8.0`, bump iOS deployment target ke `12.0`, update `image_cropper_platform_interface` ke `^7.2.0`, dan `publish_to: none`. |
| [`share_plus`](./share_plus) | `12.0.2` | Plugin untuk berbagi konten melalui share sheet bawaan platform. | Penanganan iOS (`FPPSharePlusPlugin.m`) untuk menghindari exception di iPad saat `sharePositionOrigin` tidak ditentukan. |

## Cara Penggunaan

Karena package di dalam repositori ini bersifat internal (`publish_to: none`) atau telah dimodifikasi, tambahkan melalui `git` atau `path` lokal pada `pubspec.yaml` project utama.

### Menggunakan Git Dependency

```yaml
dependencies:
  flutter_alice:
    git:
      url: https://github.com/farhan1202/Project-DESI-Package.git
      path: flutter_alice

  flutter_inappwebview:
    git:
      url: https://github.com/farhan1202/Project-DESI-Package.git
      path: flutter_inappwebview/flutter_inappwebview

  image_cropper:
    git:
      url: https://github.com/farhan1202/Project-DESI-Package.git
      path: image_cropper/image_cropper

  share_plus:
    git:
      url: https://github.com/farhan1202/Project-DESI-Package.git
      path: share_plus
```

### Menggunakan Local Path

Jika repositori ini di-clone secara lokal di sebelah project utama:

```yaml
dependencies:
  flutter_alice:
    path: ../Project-DESI-Package/flutter_alice
  flutter_inappwebview:
    path: ../Project-DESI-Package/flutter_inappwebview/flutter_inappwebview
  image_cropper:
    path: ../Project-DESI-Package/image_cropper/image_cropper
  share_plus:
    path: ../Project-DESI-Package/share_plus
```

## Catatan

- Pastikan menjalankan `flutter pub get` setelah menambahkan atau memperbarui referensi package.
- Untuk informasi detail API masing-masing package, silakan merujuk ke `README.md` di dalam direktori tiap package.
