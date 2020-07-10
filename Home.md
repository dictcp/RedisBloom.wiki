# VBF

It is a PDS for membership query for multiset. Example usecase is to check if certain users (identified ID) are in certain segments (eg. 100 segment, segment can be overlapping). The implementation is like storing a bitfield in a counting bloom filter (the implementation leverage on count-min sketch in RedisBloom). It allows a single (/fewer) query (also locality friendly) to get all the segments that a certain user belongs.

## Usage
```
127.0.0.1:6379> VBF.INITBYDIM test3 20 5
OK
127.0.0.1:6379> VBF.ADD test3 foo 1 2 3 4 5
(integer) 1
127.0.0.1:6379> VBF.QUERY test3 foo
1) (integer) 31
127.0.0.1:6379> VBF.GET test3 foo
1) (integer) 1
2) (integer) 2
3) (integer) 3
4) (integer) 4
5) (integer) 5
127.0.0.1:6379> VBF.ADD test3 foo 1 2 3 4 5 8 9
(integer) 1
127.0.0.1:6379> VBF.GET test3 foo
1) (integer) 1
2) (integer) 2
3) (integer) 3
4) (integer) 4
5) (integer) 5
6) (integer) 8
7) (integer) 9
127.0.0.1:6379> VBF.QUERY test3 foo
1) (integer) 415
```