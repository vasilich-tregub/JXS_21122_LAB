# SMPTE ST 2110 and JXS_21122 LAB

## NEW: EXPERIMENTS WITH SENDING/RECEIVING RTP9134 STREAMS USING FFMPEG TOOL

The following in series will be the tests on supporting SMPTE ST 2110 for 
the broadcast industry where the SDI-to-IP transition is in progress, in 
the spirit of work done in https://github.com/cbcrc/FFmpeg . The cited 
repo's primary goal is to decode a large format uncompressed video signal 
(SMPTE ST 2110-20); we're going to move further and embrace JPEG-XS 
compressed video signal, SMPTE ST 2110-22. 

See the first effort in folder [RTP9134_streaming](RTP9134_streaming/README.md). 
The straightforward attempt to generate an RTP9134 stream with 
`$ ffmpeg -re -i input_jxs_.mkv -an -f rtp rtp://localhost:5000` is 
defeated by shadow transcoding, and it seems there is no easy way to resolve 
this with FFmpeg's command line option settings, see details in 
[RTP9134_streaming](RTP9134_streaming/README.md). Still, the diagnostic 
is clear and reveals possible directions of tackling this problem!

## JPEG XS CODERS

The code samples in subfolders can be used to help the reader understand the working 
of the JPEG XS reference codec. Some use the static library build with the reference 
codec software, JPEG 21122, part 5, ed3, published by ISO. These are best used as 
extras with the reference software package. The other ones are independent pieces 
of code that attempt to implement JPEG XS algorithms and functions recovered in the 
course of back engineering the reference software.

In 2026, JXS sequence processing added to help the reader study 
new Temporal Differential Coding feature of ISO/IEC 21122 ed. 3,
see [JPEG XS 3rd Edition: The New Temporal Differential Coding 
(TDC) Profile](https://journal.smpte.org/periodicals/SMPTE%20Motion%20Imaging%20Journal/134/5/16/)

> Tim Bruylants, Ben Runyan, Jean-Baptiste Lorent

> The 3rd edition of JPEG XS introduces the Temporal Differential Coding 
(TDC) profile, further improving the compression efficiency over the XS 
High profile. TDC adds a wavelet-domain temporal prediction block using 
a single compressed frame buffer to reduce correlation between successive 
frames, especially in static regions, without requiring motion 
compensation or complex algorithms.

Utilities JXS_SequenceDecoder and JXS_SequenceEncoder are basically
jxs_decoder and jxs_encoder, respectively, of the ISO/IEC 21122 ed3 
part 5 reference codec package; I only added performance measurement 
lines and suppressed writing of output sequence files. You can restore 
the writing of files by undefining DO_NOT_WRITE_JXS_SEQUENCE_OUTPUT_FILES 
macro, but if you want use sample encoder/decoder you better use 
originals.

In the March 13, 2024 article [The TDC Profile](https://8kassociation.com/intopix-updates-us-on-jpeg-xs/)
by **8kassotiation** we read 
>The new TDC profiles use a concept called Temporal Differential Coding. 
That is to say, the codec takes account of changes over time as well as 
the spatial features of the image. Previously JPEG standards have focussed 
on spatial features as MPEG standards do. The codec exploits the concept of 
wavelet encoding but TDC introduces the idea of wavelet prediction. The codec 
does not use motion compensation to reduce the complexity of the processing. 
Lorent told us that the codec uses compression to create a frame buffer and 
keep it small to avoid external memory access which adds latency and takes 
a lot of power.<br/>
One of the features of the profile is that a basic frame can be sent with 
a (relatively) high level of compression, but if there is a static image, 
the subsequent frames can continue to add detail to get to a lossless image. 
Lorent gave the example of medical applications where you might need the low 
latency and high quality for applications such as endoscopy, but where static 
images are shown with a very high level of accuracy.

Intrigued by this intra/inter promise to encode the sequence without the 
resource-greedy MPEG4 motion compensation, I set out a few tests of 
encoding to/decoding from an JXS sequence extracted from SINTEL video frames 
(sintelppm.zip with this repo).

To conform to the jxs_encoder/jxs_decoder options format, an output sequence 
should be specified in my tests, even when the 
DO_NOT_WRITE_JXS_SEQUENCE_OUTPUT_FILES macro is defined.

Encoding to JXS sequence without TDC markers:

> \> JXS_SequenceEncoder.exe -f 1 -n 90 sintelppm/sintel%04d.ppm sintel-no-tdc/sintel%04d.jxc

> [image_open] Using ppm lib to parse input file <br/>
[image_open] Image: 720x306 with bitdepth=8<br/>
68 67 68 68 67 69 68 67 68 70 68 69 74 77 68 68 68 79 68 68 68 68 78 68 67 68 70 77 67 67 67 66 79 
68 67 66 67 68 71 66 67 66 66 76 66 65 64 66 77 66 65 66 73 67 66 66 66 67 69 66 65 66 66 66 77 67 
66 66 66 77 65 65 66 64 70 65 66 66 65 68 69 65 66 66 67 77 67 66 67 65 (milliseconds)

Encoding to JXS sequence with TDC markers:

> \> JXS_SequenceEncoder.exe -c p=tdc -f 1 -n 90 sintelppm/sintel%04d.ppm sinteltdc/sintel%04d.jxc

> [image_open] Using ppm lib to parse input file <br/>
[image_open] Image: 720x306 with bitdepth=8<br/>
144 181 188 199 208 232 209 219 212 214 214 214 217 214 307 222 231 221 222 217 220 215 290 211 217 
210 165 171 171 163 148 217 166 163 175 158 173 162 155 168 158 161 216 164 174 159 168 176 165 167 
169 170 233 179 180 170 178 182 174 168 163 164 225 163 161 164 163 185 161 164 177 175 234 176 167 
180 173 192 179 183 187 188 265 199 213 217 227 215 225 223 (milliseconds)

sintel%04d.ppm file size is 646K, sintel%04d.jxc file size is 81K: equal file sizes throughout the 
corresponding sequences, both with and without TDC markers.

Decoding from JXS sequence without TDC markers:

> \> JXS_SequenceDecoder -f 1 -n 90 sintel-no-tdc/sintel%04d.jxc sintelppm/sintel%04d.ppm

> Image: 720x306 3-comp@8bpp <br/>
Sampling: 1x1/1x1/1x1 <br/>
17 16 16 16 16 17 16 16 16 17 16 16 16 16 16 16 16 17 16 16 16 16 18 16 16 16 17 16 16 16 16 16 16 
16 17 16 16 17 16 16 16 16 16 16 16 16 16 16 17 16 16 16 16 16 16 16 16 15 16 16 16 16 16 16 16 16 
15 15 16 16 17 17 16 16 16 16 16 16 16 16 17 16 16 16 16 16 16 16 16 17 (milliseconds)

Decoding from JXS sequence with TDC markers:

> \> JXS_SequenceDecoder -f 1 -n 90 sintel/sintel%04d.jxc sintelppm/sintel%04d.ppm

> Image: 720x306 3-comp@8bpp <br/>
Sampling: 1x1/1x1/1x1 <br/>
22 23 23 24 23 23 23 23 23 22 23 22 23 23 23 23 23 23 23 23 23 23 24 23 23 23 20 21 20 21 21 20 20 
21 21 20 21 21 21 20 21 21 20 21 20 21 21 21 21 21 21 21 21 21 21 21 21 21 21 21 21 21 21 21 21 21 
21 22 21 21 23 23 22 22 23 23 23 23 23 23 23 23 23 23 23 23 23 23 23 23 (milliseconds)

Encoding with the TDCMLS444.12 profile:

> \> JXS_SequenceEncoder.exe -c p=tdcmls -c bw=8 -f 1 -n 90 sintelppm/sintel%04d.ppm sinteltdcmls/sintel%04d.jxc

> [image_open] Using ppm lib to parse input file <br/>
[image_open] Image: 720x306 with bitdepth=8 <br/>
192 212 222 229 234 250 245 246 254 245 257 247 261 251 260 260 253 261 252 262 251 262 265 254 264 
253 250 226 216 201 212 199 213 200 214 201 200 205 204 215 201 213 201 215 201 211 202 212 202 203 
220 203 215 204 215 207 216 204 215 205 217 205 219 205 218 204 204 215 203 196 205 228 219 231 222 
233 227 235 227 241 233 246 232 257 249 232 256 235 243 235 (milliseconds)

sintel%04d.jxc file size is 81K.

Although the encoded file's header declares that the file is encoded the tdcmls profile, it seems that 
encoding with either tdc or tdcmls profiles gives similar streams.

Encoding with MLS.12 profile (no tdc):

> \> JXS_SequenceEncoder.exe -c p=MLS.12 -f 1 -n 90 sintelppm/sintel%04d.ppm sintel-mls/sintel%04d.jxc

> [image_open] Using ppm lib to parse input file <br/>
[image_open] Image: 720x306 with bitdepth=8 <br>
92 90 90 90 91 91 90 93 91 90 90 90 90 90 91 90 90 90 90 90 89 90 90 91 91 90 85 83 84 84 84 85 83 
83 83 83 82 83 86 82 82 82 82 81 82 83 84 82 82 82 83 83 82 83 87 84 84 84 83 83 82 83 83 82 84 82 
84 82 82 75 74 75 75 75 76 74 75 74 76 74 75 74 77 76 75 75 75 75 74 75 (milliseconds)

Encoded with MLS.profile, sintel%04d.jxc file size varies through the sequence:

> 512K 511K 511K 511K 511K 511K 511K 511K 511K 511K 511K 511K 511K 511K 512K 512K 512K 511K 512K 512K 
512K 512K 511K 511K 511K 511K 443K 430K 423K 421K 419K 420K 420K 418K 418K 416K 415K 412K 411K 409K 
408K 405K 403K 403K 402K 401K 401K 401K 403K 404K 404K 405K 404K 406K 406K 406K 406K 405K 405K 405K 
406K 408K 408K 408K 407K 406K 405K 405K 403K 315K 313K 313K 313K 314K 314K 314K 315K 315K 316K 316K 
317K 317K 318K 318K 318K 318K 318K 318K 319K 319K

The jxs_decoder code of sample decoder with 21122 reference codec computes bitstream_buf_max_size 
looking into only the first jxc file of the sequence (line 144, programs/xs_dec_main.c). If there 
is a greater file in the sequence, the function fileio_read, in line 306, fails. In 
JXS_SequenceDecoder, I compute bitstream_buf_max_size over the entire sequence (lines 71-83).

Decoding from JXS sequence encoded with MLS.12 profile:

> \> JXS_SequenceDecoder -f 1 -n 90 sintel-mls/sintel%04d.jxc sintelppm/sintel%04d.ppm

> Image: 720x306 3-comp@8bpp <br/>
Sampling: 1x1/1x1/1x1 <br/>
41 36 37 37 43 38 40 40 40 39 38 37 39 36 37 37 36 36 37 36 36 37 39 37 37 38 35 35 35 32 32 40 35 
35 34 35 35 33 32 32 31 31 31 31 32 32 31 32 32 34 34 34 32 31 31 31 31 31 31 32 33 40 37 37 37 37 
34 34 33 27 27 26 27 27 28 28 29 29 27 27 27 26 27 28 27 27 28 28 29 28 (milliseconds)
