# Image Viewers

## XnView
https://www.xnview.com

* jpeg-xl 0.1 support was added in Version 0.97.0 ([Tracker](https://www.xnview.com/mantisbt/view.php?id=1845))
* jpeg-xl 0.3 support was added in Version 0.98.2 ([Tracker](https://www.xnview.com/mantisbt/view.php?id=1976))
* [Changelog](https://newsgroup.xnview.com/viewforum.php?f=82)

## ImageGlass
https://imageglass.org/  
https://github.com/d2phap/ImageGlass

* jpeg-xl support was added Jan 9 2021 ([Tracker](https://github.com/d2phap/ImageGlass/pull/962))
* jpeg-xl support is broken currently, because of a bug in ImageMagick version 7.0.11-3 and below  
  (now fixed in ImageMagick 7.0.11-4 / Magick.Native.2021.3.21.236 / Magick.NET 7.23.3.0)

### partially working revision
```
git clone --recursive https://github.com/d2phap/ImageGlass
cd ImageGlass
git checkout -b jpegxl 16c7f9a64b61b5122ac30451dacda356c164d92e
```

# Tools

## ImageMagick
https://imagemagick.org

* jpeg-xl support was added in Version 7.0.10-54
* [Changelog](https://github.com/ImageMagick/ImageMagick/blob/main/ChangeLog)

# Online Tools

## Sqoosh (GoogleChromeLabs)
https://squoosh.app/
* [Github](https://github.com/GoogleChromeLabs/squoosh)

# Others

## jpegxl-wic
Shows thumbnails in Windows Explorer for jpeg-xl files using WIC (Windows Imaging Component)
* https://github.com/mirillis/jpegxl-wic

## jxl-winthumb
A JPEG XL (*.jxl) thumbnail handler for Windows File Explorer
* https://github.com/saschanaz/jxl-winthumb

## MegaPixel-QT (Python)
Lightweight Encoder GUI for multiple encoders including jpeg-xl  
https://github.com/Alkl58/MegaPixel-Qt  

## MegaPixel (WPF) [currently discontinued]
Lightweight Encoder GUI for multiple encoders including jpeg-xl  
https://github.com/Alkl58/MegaPixel