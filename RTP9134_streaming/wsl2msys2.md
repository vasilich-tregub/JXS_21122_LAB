# ffmpeg: enable jpegxs codec

## Notice
FFmpeg is an open source project licensed under LGPL and GPL. See https://www.ffmpeg.org/legal.html. You are solely responsible for determining if your use of FFmpeg requires any additional licenses. Intel is not responsible for obtaining any such licenses, nor liable for any licensing fees due, in connection with your use of FFmpeg.

This section explains how libSvtJpegxs can be added to FFMPEG as an external codec
for use in WSL2 / MSYS2 development environments.

Experiments with the JPEG-XS codec may require a lot of FFMPEG rebuilds, so this
guide gives an option of compiling FFMPEG with only a subset of components to
decrease compilation time to minimum.

## Linux(WSL2) ffmpeg plugin

### Notice
FFmpeg is an open source project licensed under LGPL and GPL. See 
https://www.ffmpeg.org/legal.html. You are solely responsible for determining if your 
use of FFmpeg requires any additional licenses. Intel is not responsible for obtaining 
any such licenses, nor liable for any licensing fees due, in connection with your use 
of FFmpeg.

The narrative is for a fresh installation of Ubuntu 24.04 (Noble Numbat) distribution 
into WSL2, but the section on the FFMPEG configuration can be used by 'pure Linux 
developers' who may be dealing with necessity to build FFMPEG many times a day.

### 1. Install toolchain for a fresh installation of Ubuntu 24.04:
```
sudo apt install build-essential
sudo apt install git
sudo apt install cmake
sudo apt install yasm
```
### 2. Git clone SVT-JPEG-XS
```
cd $HOME/
git clone https://github.com/vasilich-tregub/SVT-JPEG-XS.git
```
### 3. Export installation location:
```
mkdir -p $HOME/install-dir
export INSTALL_DIR="$HOME/install-dir"
export LD_LIBRARY_PATH="$INSTALL_DIR/lib:${LD_LIBRARY_PATH}"
export PKG_CONFIG_PATH="$INSTALL_DIR/lib/pkgconfig:${PKG_CONFIG_PATH}"
```
(Do not forget to save these env vars to your profile, otherwise you have to 
make this exports with each new login.)
### 4. Build SVT-JPEG-XS
```
cd $HOME/SVT-JPEG-XS
cmake -B buildrelease -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$INSTALL_DIR && \
cmake --build buildrelease -j10 --config Release --target install
```
### 5. Prepare FFmpeg build
Some components of FFmpeg require, besides yasm, also NASM compiler:
```
sudo apt install nasm
```
Git clone FFMPEG:
```
cd $HOME/
git clone https://git.ffmpeg.org/ffmpeg.git
```
With Ubuntu 24.04 distros, many external libraries can now be apt installed:
```
sudo apt install libdav1d-dev
sudo apt install libsdl2-dev
```
The library libsvtav1 can also be apt installed, only you have to install two
packages: 
```
sudo apt install libsvtav1-dev libsvtav1enc-dev
```
You only may need the libsvtav1 codec if you plan to checkout ffmpeg to `release/7.1`.

### 6. Checkout to 7.1 and apply patch:

```
  cd $HOME/ffmpeg
  git checkout release/7.1
```
```
  git apply <jpeg-xs-repo>/ffmpeg-plugin/enable-libsvtjpegxs.patch
```
When using `enable-libsvtjpegxs.patch`, you should not copy `libsvtjpegxs(dec,enc).c` 
files to `libavcodec/` manually. These files are included with the patch.

### 7. FFmpeg configure

When configuring, add jpegs-related keys
```
./configure --prefix=$HOME/install-dir --bindir=$HOME/bin --enable-libsvtjpegxs \
--enable-decoder='libsvtjpegxs' --enable-encoder='libsvtjpegxs'
```
### 8. make, make install
```
make -j10
make install
```
You can use a newly build FFMPEG with libsvtjpegxs encoder.

### 8 Demonstration
Let us transcode a video file \<videofilename>.mp4 using jpegxs encoder for output. In this
example, we also change the container but you can stay with the original container, if you like:
```
cd $HOME/bin
$ ./ffmpeg -i \<videofilename>.mp4 -c:v jpegxs -bpp 1 \<videofilename>_jxs.mkv
```
The console output confirms that we re-encode the video stream with a `jpegxs` encoder. For example:
```
   Stream #0:0 -> #0:0 (h264 (native) -> jpegxs (libsvtjpegxs))
```
You can also verify the info with `ffprobe`.

You can replay `<videofilename>_jxs.mkv` with your newly compiled ffplay, but not with
a standard player: maybe this would change when ISO21122 becomes well establshed.

And finally, you can verify that an individual frame extracted from the video file is
an image encoded in jpegxs format: the output of this command
```
$ ./ffmpeg -ss 00:00:01 -i <videofilename>_jxs.mkv -frames:v 1 -c:v jpegxs -bpp 1 <videofilename>_oneframe.jxs
```
, `<videofilename>_oneframe.jxs`, can be decoded with SvtJpegxsDecApp or Fraunhofer's 
jxs\_decoder or viewed with a dedicated jpegxs viewer of your choice.

## Windows (MSYS2) ffmpeg plugin

### Notice
FFmpeg is an open source project licensed under LGPL and GPL. See 
https://www.ffmpeg.org/legal.html. You are solely responsible for determining 
if your use of FFmpeg requires any additional licenses. Intel is not responsible 
for obtaining any such licenses, nor liable for any licensing fees due, in connection 
with your use of FFmpeg.

### Preliminary
First, install MSYS2 and build SVT-JPEG-XS, as described in MSYS2build.md of the 
root folder in https://github.com/vasilich-tregub/SVT-JPEG-XS .
NOTE item 3 of the first list in MSYS2build.md
```
3. Run MSYS2 UCRT64 terminal. All MSYS2 commands of this guide must be run in the 
   __MSYS2 UCRT64__ terminal only!
```

Export installation location:
```
mkdir -p $HOME/install-dir
export INSTALL_DIR="$HOME/install-dir"
export LD_LIBRARY_PATH="$INSTALL_DIR/lib:${LD_LIBRARY_PATH}"
export PKG_CONFIG_PATH="$INSTALL_DIR/lib/pkgconfig:${PKG_CONFIG_PATH}"
```
(Do not forget to save these env vars to your profile, otherwise you have to 
make this exports with each new login.)

### 1. Prepare FFmpeg build
Some components of FFmpeg require, besides yasm, also NASM compiler:
```
pacboy -S nasm:u
```
Git clone FFMPEG:
```
cd $HOME/
git clone https://git.ffmpeg.org/ffmpeg.git
```
External libraries can be pacboy-installed:
```
pacboy -S dav1d:u
pacboy -S SDL2:u
```
The libraries svt-av1 and vmaf can also be apt installed:
```
pacboy -S svt-av1:u
pacboy -S vmaf:u
```
Netflix's vmaf is used to assess perceptual visual quality of video.

pkg-config is already installed (with pacboy -S toolchain:u), so you can verify 
`pkg-config --libs SvtAv1Enc`.

### 2 Checkout to branch7.1 and apply patch

```
  cd $HOME/ffmpeg
  git checkout release/7.1
```
```
  git apply <jpeg-xs-repo>/ffmpeg-plugin/enable-libsvtjpegxs.patch
```
When using `enable-libsvtjpegxs.patch`, you should not copy `libsvtjpegxs(dec,enc).c` 
files to `libavcodec/` manually. These files are included with the patch.

### 3 FFmpeg configure

```
./configure --prefix=$HOME/install-dir --bindir=$HOME/bin --enable-libsvtjpegxs \
--enable-decoder='libsvtjpegxs' --enable-encoder='libsvtjpegxs'
```

### 3. make, make install
The only eyebrow-raising detail of the following operations is the `make` tool name 
from the `mingw-w64-ucrt64-x86_64-toolchain` packet group -- `mingw32-make`. Is it 
somehow related to the 32-bit architecture? No more than the symbol _WIN32 in
MSVC. GNU projects use so-called "GNU triplets" to specify architecture 
information. A triplet has this format: `machine-vendor-operatingsystem`.
See explanation in the answer to SO question 
https://stackoverflow.com/questions/47585357/why-do-mingw-binaries-have-such-complicated-names-e-g-i686-w64-mingw32 .
So, mingw32 -- in this context -- is a marker of (fictitious?) operating system!
```
mingw32-make -j10
mingw32-make install
```
You can use a newly build FFMPEG with libsvtjpegxs encoder.
