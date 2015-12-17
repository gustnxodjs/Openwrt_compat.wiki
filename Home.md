Welcome to the Openwrt_compat wiki!

skb info
http://amsekharkernel.blogspot.kr/2014/08/what-is-skb-in-linux-kernel-what-are.html

http://lxr.free-electrons.com/source/include/linux/skbuff.h?v=3.13


grep -r "a" ./* 로 현재 위치에 a가 들어가는 문서를 찾을 수 있다.

/include/uapi/linux/tcp.h 에 tcphdr이 정의되어 있다.




router mac다
C4:6E:1F:ED:3F:25

moon's macbook
b8:e8:56:01:2d:78

밀린거같다





[27299.750000] Destination MAC=0:0:b8:9:8a:91
[27299.750000] h_proto : 3f27
[27299.760000] Source MAC=8a:91:84:b0:c4:6e
[27299.760000] Destination MAC=d0:0:3c:0:b8:9
[27299.770000] h_proto : 1fed
[27304.650000] Source MAC=84:b0:c4:6e:1f:ed
[27304.660000] Destination MAC=0:0:b8:9:8a:91
[27304.660000] h_proto : 3f27
[27310.390000] Source MAC=8a:91:84:b0:c4:6e
[27310.390000] Destination MAC=d0:0:3c:0:b8:9
[27310.390000] h_proto : 1fed
[27312.560000] Source MAC=2d:78:c4:6e:1f:ed
[27312.560000] Destination MAC=0:0:b8:e8:56:1
[27312.560000] h_proto : 3f26
[27312.570000] Source MAC=56:1:2d:78:c4:6e
[27312.570000] Destination MAC=d0:0:da:0:b8:e8
[27312.580000] h_proto : 1fed
[27313.520000] Source MAC=56:1:2d:78:c4:6e
[27313.520000] Destination MAC=50:0:da:0:b8:e8
[27313.520000] h_proto : 1fed
[27313.530000] Source MAC=56:1:2d:78:c4:6e
[27313.530000] Destination MAC=50:0:da:0:b8:e8
[27313.540000] h_proto : 1fed
[27313.730000] Source MAC=56:1:2d:78:c4:6e
[27313.740000] Destination MAC=50:0:da:0:b8:e8
[27313.740000] h_proto : 1fed
[27313.750000] Source MAC=56:1:2d:78:c4:6e
[27313.760000] Destination MAC=50:0:da:0:b8:e8
[27313.760000] h_proto : 1fed
[27313.790000] Source MAC=56:1:2d:78:c4:6e
[27313.800000] Destination MAC=50:0:3c:0:b8:e8
[27313.800000] h_proto : 1fed
[27313.800000] Source MAC=56:1:2d:78:c4:6e
[27313.810000] Destination MAC=50:0:3c:0:b8:e8
[27313.810000] h_proto : 1fed
[27314.000000] Source MAC=56:1:2d:78:c4:6e
[27314.010000] Destination MAC=50:0:da:0:b8:e8
[27314.010000] h_proto : 1fed
[27317.700000] Source MAC=2d:78:c4:6e:1f:ed
[27317.700000] Destination MAC=0:0:b8:e8:56:1
[27317.710000] h_proto : 3f26
[27317.710000] Source MAC=2d:78:c4:6e:1f:ed
[27317.720000] Destination MAC=0:0:b8:e8:56:1
[27317.720000] h_proto : 3f26
[27320.160000] Source MAC=5e:0:0:1:c4:6e
[27320.160000] Destination MAC=8:2:0:0:1:0
[27320.160000] h_proto : 1fed
[27320.170000] Source MAC=0:0:0:1:c4:6e
[27320.170000] Destination MAC=8:2:0:0:33:33
[27320.170000] h_proto : 1fed
[27320.220000] Source MAC=5e:0:0:1:c4:6e
[27320.220000] Destination MAC=8:2:0:0:1:0
[27320.220000] h_proto : 1fed
[27322.720000] Source MAC=2d:78:c4:6e:1f:ed
[27322.720000] Destination MAC=0:0:b8:e8:56:1
[27322.720000] h_proto : 3f26
[27322.730000] Source MAC=2d:78:c4:6e:1f:ed
[27322.730000] Destination MAC=0:0:b8:e8:56:1
[27322.730000] h_proto : 3f26
[27324.280000] Source MAC=ff:0:a:21:c4:6e
[27324.290000] Destination MAC=8:2:0:0:33:33
[27324.290000] h_proto : 1fed
[27324.910000] Source MAC=ff:1:2d:78:c4:6e
[27324.910000] Destination MAC=8:2:0:0:33:33
[27324.920000] h_proto : 1fed
[27327.210000] Source MAC=0:0:0:fb:c4:6e
[27327.220000] Destination MAC=8:2:0:0:33:33
[27327.220000] h_proto : 1fed
[27327.860000] Source MAC=56:1:2d:78:c4:6e
[27327.860000] Destination MAC=d0:0:da:0:b8:e8
[27327.860000] h_proto : 1fed
[27329.200000] Source MAC=5e:0:0:fb:c4:6e
[27329.200000] Destination MAC=8:2:0:0:1:0
[27329.210000] h_proto : 1fed
[27329.970000] Source MAC=ff:5e:1f:fa:c4:6e
[27329.970000] Destination MAC=8:2:0:0:33:33
[27329.980000] h_proto : 1fed
[27340.000000] Source MAC=2d:78:c4:6e:1f:ed
[27340.000000] Destination MAC=0:0:b8:e8:56:1
[27340.000000] h_proto : 3f26
[27340.010000] Source MAC=56:1:2d:78:c4:6e
[27340.010000] Destination MAC=d0:0:da:0:b8:e8
[27340.020000] h_proto : 1fed
[27345.010000] Source MAC=2d:78:c4:6e:1f:ed
[27345.010000] Destination MAC=0:0:b8:e8:56:1
[27345.010000] h_proto : 3f26
[27345.820000] Source MAC=0:0:0:1:c4:6e
[27345.820000] Destination MAC=8:2:0:0:33:33
[27345.820000] h_proto : 1fed
[27350.140000] Source MAC=56:1:2d:78:c4:6e
[27350.140000] Destination MAC=d0:0:da:0:b8:e8
[27350.140000] h_proto : 1fed
[27355.970000] Source MAC=ba:15:a3:ed:c4:6e
[27355.980000] Destination MAC=50:0:da:0:4:1b
[27355.980000] h_proto : 1fed
[27356.010000] Source MAC=ba:15:a3:ed:c4:6e
[27356.020000] Destination MAC=50:0:da:0:4:1b
[27356.020000] h_proto : 1fed
[27356.060000] Source MAC=ba:15:a3:ed:c4:6e
[27356.060000] Destination MAC=50:0:da:0:4:1b
[27356.070000] h_proto : 1fed
[27356.100000] Source MAC=ba:15:a3:ed:c4:6e
[27356.110000] Destination MAC=50:0:da:0:4:1b
[27356.110000] h_proto : 1fed
[27356.230000] Source MAC=ba:15:a3:ed:c4:6e
[27356.230000] Destination MAC=50:0:3c:0:4:1b
[27356.240000] h_proto : 1fed
[27356.270000] Source MAC=ba:15:a3:ed:c4:6e
[27356.270000] Destination MAC=50:0:3c:0:4:1b
[27356.280000] h_proto : 1fed
[27361.060000] Source MAC=ba:15:a3:ed:c4:6e
[27361.060000] Destination MAC=50:0:da:0:4:1b
[27361.070000] h_proto : 1fed
[27361.100000] Source MAC=ba:15:a3:ed:c4:6e
[27361.100000] Destination MAC=50:0:da:0:4:1b
[27361.110000] h_proto : 1fed
[27361.220000] Source MAC=ba:15:a3:ed:c4:6e
[27361.220000] Destination MAC=50:0:3c:0:4:1b
[27361.230000] h_proto : 1fed
[27361.260000] Source MAC=ba:15:a3:ed:c4:6e
[27361.270000] Destination MAC=50:0:3c:0:4:1b
[27361.270000] h_proto : 1fed
[27362.980000] Source MAC=de:1d:8a:b8:c4:6e
[27362.990000] Destination MAC=50:0:da:0:4c:ed
[27362.990000] h_proto : 1fed
[27363.330000] Source MAC=de:1d:8a:b8:c4:6e
[27363.330000] Destination MAC=50:0:da:0:4c:ed
[27363.340000] h_proto : 1fed
[27363.680000] Source MAC=de:1d:8a:b8:c4:6e
[27363.680000] Destination MAC=50:0:da:0:4c:ed
[27363.690000] h_proto : 1fed
[27364.010000] Source MAC=de:1d:8a:b8:c4:6e
[27364.020000] Destination MAC=50:0:da:0:4c:ed
[27364.020000] h_proto : 1fed
[27367.280000] Source MAC=2d:78:c4:6e:1f:ed
[27367.280000] Destination MAC=0:0:b8:e8:56:1
[27367.280000] h_proto : 3f26
[27367.290000] Source MAC=56:1:2d:78:c4:6e
[27367.290000] Destination MAC=d0:0:da:0:b8:e8
[27367.300000] h_proto : 1fed
[27372.290000] Source MAC=2d:78:c4:6e:1f:ed
[27372.290000] Destination MAC=0:0:b8:e8:56:1
[27372.290000] h_proto : 3f26
[27372.300000] Source MAC=2d:78:c4:6e:1f:ed
[27372.300000] Destination MAC=75:0:b8:e8:56:1
[27372.310000] h_proto : 3f26
[27376.750000] Source MAC=ce:6:c1:a3:c4:6e
[27376.760000] Destination MAC=50:0:da:0:b8:d9
[27376.760000] h_proto : 1fed
[27376.830000] Source MAC=ce:6:c1:a3:c4:6e
[27376.840000] Destination MAC=50:0:da:0:b8:d9
[27376.840000] h_proto : 1fed
[27376.960000] Source MAC=ce:6:c1:a3:c4:6e
[27376.970000] Destination MAC=50:0:da:0:b8:d9
[27376.970000] h_proto : 1fed
[27377.300000] Source MAC=2d:78:c4:6e:1f:ed
[27377.310000] Destination MAC=0:0:b8:e8:56:1
[27377.310000] h_proto : 3f26
[27377.320000] Source MAC=2d:78:c4:6e:1f:ed
[27377.320000] Destination MAC=0:0:b8:e8:56:1
[27377.320000] h_proto : 3f26
[27382.450000] Source MAC=56:1:2d:78:c4:6e
[27382.450000] Destination MAC=d0:0:da:0:b8:e8
[27382.460000] h_proto : 1fed
[27385.450000] Source MAC=2:12:7a:fb:c4:6e
[27385.450000] Destination MAC=50:0:da:0:c4:9a
[27385.460000] h_proto : 1fed
[27385.480000] Source MAC=2:12:7a:fb:c4:6e
[27385.480000] Destination MAC=50:0:da:0:c4:9a
[27385.490000] h_proto : 1fed
[27385.520000] Source MAC=2:12:7a:fb:c4:6e
[27385.520000] Destination MAC=50:0:da:0:c4:9a
[27385.530000] h_proto : 1fed
[27385.550000] Source MAC=2:12:7a:fb:c4:6e
[27385.560000] Destination MAC=50:0:da:0:c4:9a
[27385.560000] h_proto : 1fed
[27385.590000] Source MAC=2:12:7a:fb:c4:6e
[27385.590000] Destination MAC=50:0:da:0:c4:9a
[27385.600000] h_proto : 1fed
[27386.630000] Source MAC=31:89:a7:15:c4:6e
[27386.630000] Destination MAC=50:0:da:0:20:55
[27386.630000] h_proto : 1fed
[27394.560000] Source MAC=2d:78:c4:6e:1f:ed
[27394.560000] Destination MAC=0:0:b8:e8:56:1
[27394.560000] h_proto : 3f26
[27394.570000] Source MAC=84:b0:c4:6e:1f:ed
[27394.570000] Destination MAC=0:0:b8:9:8a:91
[27394.580000] h_proto : 3f27
[27394.580000] Source MAC=56:1:2d:78:c4:6e
[27394.580000] Destination MAC=d0:0:da:0:b8:e8
[27394.590000] h_proto : 1fed
[27394.940000] Source MAC=32:ab:58:79:c4:6e
[27394.950000] Destination MAC=50:0:3c:0:ac:bc
[27394.950000] h_proto : 1fed
[27394.980000] Source MAC=32:ab:58:79:c4:6e
[27394.990000] Destination MAC=50:0:3c:0:ac:bc