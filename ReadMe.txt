These are example data saved from a Tektronix MSO68B scope.  The data was acquired with 
16-bit voltage resolution.  Channel 1 is a frequency-chirped sine wave.  Channel 2 is a 
constant-frequency sine wave.  Channels 3-8 were disconnected, and only recorded 
digitizer noise.

The included PDF and PNG show the data plotted.

Example data in different formats are included:
    CSV/Tek001_ALL.csv - Comma-Separated Value ASCII format saved directly by the scope.
        All scope channels in one file.
    CSV/Tek001_ALL_NoHeader.csv - The same as CSV/Tek001_ALL.csv without the metadata header.
    DIG/dev33_ch{1..8}.dig - NTS binary data file format converted from LANL (M-9) binary 
        format (NUM-DAT) by xlv17r in MATLAB.
    MAT/Tek000_ch{1..8}.mat - MATLAB binary data file format saved directly by the scope.
        One file per scope channel.
    NUM/DEV33.{DAT,NUM} - LANL (M-9) binary data file format saved by RunDig 2.7.  All 
        scope channels in one file.
    WFM/Tek001_ch{1..8}.wfm - Tektronix Waveform file format saved directly by the scope.
        One file per scope channel.

Data in all formats agrees within round-off error. 

For additional information on the NUM-DAT format see LA-UR-26-20193
This data was approved for public release via LA-UR-26-20292