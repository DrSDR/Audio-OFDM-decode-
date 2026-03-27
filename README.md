decode audio ofdm text message.
message contains amazon gift card code.
details of signal:

fs = 8khz

signal starts with audio linear chirp
8000 samples total
chirp goes from 300hz to 3khz in one second

after chirp is 512 samples of dead time.

after dead time is pilot block, 8703 samples.

followed by data block 8703 samples.

data block phase is related to pilot block phase.

fft size = 8703

since audio and not i/q,  only half of the fft is needed.

bits start at bin 129 

number of bits = 4096

bit0 = 180 degrees

bit1 = 0 degrees

nchar = 512

take fft of pilot block
take fft of data block

then   abs (  angle( fft_data ./ fft_pilot)  )

0 = bit1
pi = bit0


bits start at bin 129
number of bits = 4096

each char is 8bits

good luck


