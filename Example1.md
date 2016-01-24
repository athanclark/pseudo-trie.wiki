````
$ :set -XScopedTypeVariables
$ let p1 :: NE.NonEmpty String = NE.fromList ["seg1", "seg2"]
$ let pt1 :: DTP.PseudoTrie String Int = DTP.Rest p1 1
$ DTP.lookup p1 pt1
Just 1
$ DTP.beginsWith pt1 "seg1"
True
$ DTP.assign (NE.fromList ["seg1", "seg2alt"]) (Just 2) pt1 :: DTP.PseudoTrie String Int
More ("seg1",Nothing) (Rest ("seg2" :| []) 1 :| [Rest ("seg2alt" :| []) 2])
$ let pt2 = it
$ DTP.toAssocs pt2
[("seg1" :| ["seg2"],1),("seg1" :| ["seg2alt"],2)]
````