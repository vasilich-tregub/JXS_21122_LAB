# Generating RTP 9134 Stream

You can generate an RTP stream using FFmpeg. In particular, you can generate an RTP 9134 stream.
RTP 9134 defines RTP Payload Format for ISO/IEC 21122 (JPEG XS).

To build an JPEG-XS aware FFmpeg tool, configure your FFmpeg repo with --enable-libsvtjpegxs key, 
like this: 
>$ ./configure --prefix=$HOME/install-dir --bindir=$HOME/bin --enable-libsvtjpegxs --enable-decoder='libsvtjpegxs' --enable-encoder='libsvtjpegxs'

You can use an official SVT-JPEG-XS github repo or you can use my March 2025 fork https://github.com/vasilich-tregub/SVT-JPEG-XS 
which has a detailed guide on configuring and compiling an JPEG-XS aware FFmpeg, see also 
wsl2msys2.md here.

To accelerate a compiling/building process and minimize the software footprint, you can follow 
the guide in my repo and build an FFmpeg tools with a minimum set of features. Using FFmpeg 
docs, you can add an rtp protocol and other features to a configuration command line. However, 
you better turn off a frugality mode and configure FFmpeg with a typical set of features using 
a configure command line as shown above and also in an updated wsl2msys2.md here.

Test newly build FFmpeg tools: transcode a video file to use a libsvtjpegxs codec:

> $ ffmpeg/ffmpeg -i input_h264.mp4 -c:v jpegxs -bpp 1 -c:a copy output_jxs.mkv

`input_h264.mp4` can be any video file that your FFmpeg build recognizes for input. 

In this folder, find the jxs-encoded video file `starwars_jxs_10s.mkv` that you can use for 
tests.

The first experiment can be a generation of RTP9134 stream with FFmpeg and a playback of this 
stream with FFplay.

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

The next experiment can be sending/receiving RTP stream over a network link.

Receiving the stream with FFmpeg tool (instead of FFplay), you can test capabilities of media 
transfer through RTP, like performance, reliability, and quality of service. More tests will be 
described soon.


