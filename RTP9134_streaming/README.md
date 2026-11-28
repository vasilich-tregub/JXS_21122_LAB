# Generating RTP 9134 Stream

You can generate an RTP stream using FFmpeg. Aiming at ST2110-22 hardware, you want 
to generate an RTP 9134 stream. RTP 9134 defines RTP Payload Format for ISO/IEC 21122 (JPEG XS).

To build an JPEG-XS aware FFmpeg tool, configure your FFmpeg repo with --enable-libsvtjpegxs 
option, like this: 
>$ ./configure --prefix=$HOME/install-dir --bindir=$HOME/bin --enable-libsvtjpegxs --enable-decoder='libsvtjpegxs' --enable-encoder='libsvtjpegxs'

You can use an official SVT-JPEG-XS github repo or you can use my March 2025 fork https://github.com/vasilich-tregub/SVT-JPEG-XS 
which has a detailed guide on configuring and compiling an JPEG-XS aware FFmpeg, see also 
wsl2msys2.md here.

To accelerate a compiling/building process and minimize the software footprint, you can follow 
the guide in my repo and build an FFmpeg tools with a minimum set of features. Using FFmpeg 
docs, you can add an rtp protocol and other features to a configuration command line. However, 
you better turn off a frugality mode and configure FFmpeg with a typical set of features using 
a configure command line as shown above and also in an updated wsl2msys2.md here.

Test newly build FFmpeg tools: transcode a video file using the libsvtjpegxs codec:

> $ ffmpeg/ffmpeg -i input_h264.mp4 -c:v jpegxs -bpp 1 -c:a copy output_jxs.mkv

`input_h264.mp4` can be any video file that your FFmpeg build recognizes for input. 

In this folder, find the jxs-encoded video file `starwars_jxs_10s.mkv` that you can use for 
tests.

The first experiment can be to generate an RTP stream from a jpegxs-encoded file using FFmpeg, 
and then to play back this stream with FFplay.

## Straitforward Attempt

Open two Linux/UCRT64 terminals.

In the first terminal, with the FFmpeg tools built and tested, you generate an SDP file which 
you later feed, for example, to FFplay:

> $ ffmpeg/ffmpeg -re -i starwars_jxs_10s.mkv -an -f rtp rtp://localhost:5000 -sdp_file st2110.sdp

Run this command, make sure the file st2110.sdp appears in your folder, and stop the stream (ctrl-C). 
Examine the generated sdp file to grasp the info communicated with this file.

Start the stream again, this time you can loop playback of the input file indefinitely:

> $ ffmpeg/ffmpeg -re -stream_loop -1 -i starwars_jxs_10s.mkv -an -f rtp rtp://localhost:5000

In the second terminal, you can play back the video of this RTP stream with the command

> $ ffmpeg/ffplay -protocol_whitelist 'file,udp,rtp' -i st2110.sdp

The player plays back the video content of jpegxs-encoded input file. **The only problem is that 
the RTP stream is NOT an RTP 9134 stream**. FFmpeg does transcode the data at the output, as you 
can see it in your console!

```
Input #0, matroska,webm, from 'starwars_jxs_10s.mkv':
  Metadata:
    title           : Rogue One - A Star Wars Story - Theatrical Trailer
    ...
  Duration: 00:00:10.57, start: -0.006000, bitrate: 12480 kb/s
  Stream #0:0: Video: jpegxs (libsvtjpegxs) (jxs  / 0x2073786A), yuv420p(tv, bt709, progressive), 1920x816, SAR 1:1 DAR 40:17, 23.94 fps, 23.94 tbr, 1k tbn (default)
      Metadata:
        HANDLER_NAME    : VideoHandler
        VENDOR_ID       : [0][0][0][0]
        ENCODER         : Lavc61.19.101 libsvtjpegxs
        DURATION        : 00:00:10.568000000
        ...
Stream mapping:
  Stream #0:0 -> #0:0 (jpegxs (libsvtjpegxs) -> mpeg4 (native))
  ...
Output #0, rtp, to 'rtp://localhost:5000':
  Metadata:
    title           : Rogue One - A Star Wars Story - Theatrical Trailer
    ...
    encoder         : Lavf61.7.103
  Stream #0:0: Video: mpeg4, yuv420p(tv, bt709, progressive), 1920x816 [SAR 1:1 DAR 40:17], q=2-31, 200 kb/s, 23.94 fps, 90k tbn (default)
      Metadata:
        HANDLER_NAME    : VideoHandler
        VENDOR_ID       : [0][0][0][0]
        DURATION        : 00:00:10.568000000
        encoder         : Lavc61.19.101 mpeg4
      Side data:
        cpb: bitrate max/min/avg: 0/0/200000 buffer size: 0 vbv_delay: N/A
        ...
    ...
```

**Stream mapping:<br/>
  &nbsp;&nbsp;Stream #0:0 -> #0:0 (jpegxs (libsvtjpegxs) -> mpeg4 (native))**

Note that the transcoding could be gleaned from the st2110.sdp file `a=rtpmap:96 MP4V-ES/90000`. 
Our sdp file (st2110.sdp) is named, least to say, prematurely.

Now, if you disable transcoding by explicitly copying the video,

> $ ffmpeg/ffmpeg -re -i starwars_jxs_10s.mkv -c:v copy -an -f rtp rtp://localhost:5000

then FFmpeg reports that
```
Stream mapping:
  Stream #0:0 -> #0:0 (copy)
[rtp @ 0x...] Unsupported codec jpegxs
[out#0/rtp @ 0x...] Could not write header (incorrect codec parameters ?): Operation not permitted
```

If you explicitly specify the output encoding by
> $ ffmpeg/ffmpeg -re -i starwars_jxs_10s.mkv -c:v libsvtjpegxs -an -f rtp rtp://localhost:5000

console printout shows that FFmpeg knows about the libsvtjpegxs encoder,
```
Stream mapping:
  Stream #0:0 -> #0:0 (jpegxs (libsvtjpegxs) -> jpegxs (libsvtjpegxs))
  ...
libsvtjpegxs Encoder require -bpp(bits per pixel) param
[vost#0:0/libsvtjpegxs @ 0x...] Error while opening encoder - maybe incorrect parameters such as bit_rate, rate, width or height.
[vf#0:0 @ 0x...] Error sending frames to consumers: Option not found
[vf#0:0 @ 0x...] Task finished with error code: -1414549496 (Option not found)
[vf#0:0 @ 0x...] Terminating thread with return code -1414549496 (Option not found)
double free or corruption (!prev)
[vost#0:0/libsvtjpegxs @ 0x...] Could not open encoder before EOF
[vost#0:0/libsvtjpegxs @ 0x...] Task finished with error code: -22 (Invalid argument)
[vost#0:0/libsvtjpegxs @ 0x...] Terminating thread with return code -22 (Invalid argument)
Aborted (core dumped)
```
but cannot send frames to consumers.

Being fed a bit_rate parameter,
> $ ffmpeg/ffmpeg -re -i starwars_jxs_10s.mkv -c:v libsvtjpegxs -bpp 1 -an -f rtp rtp://localhost:5000

FFmpeg discloses that libsvtjpegxs is unsupported 

```
[rtp @ 0x...] Unsupported codec jpegxs
[out#0/rtp @ 0x...] Could not write header (incorrect codec parameters ?): Operation not permitted
```

And the first task is to teach FFmpeg to encapsulate jpegxs-encoded chunks into an RTP stream.

TODO: teach FFmpeg to deliver RTP 9134 stream.