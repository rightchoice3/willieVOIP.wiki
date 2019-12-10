All SCCP payloads start with:
Data Length (excluding header version)
Header Version
Message ID

The Message IDS and their corresponding inputs are below:

RegisterReq (1):\
DeviceName\
reserved_for_future_use\
instance\
StationIpAddr\
Device Type 4 bytes\
Max num of concurrent RTP streams
Active RTP streams
Protocol Version (1 byte)
unknown 1
phoneFeatures (2 bytes)
Max number of conncurent confrences 0 

Unknown (CTLS)