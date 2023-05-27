
# Protocols for server client communication


|      Feat     |   Request from client   |          ACK from server          |                            Remarks                            |
|:-------------:|:-----------------------:|:---------------------------------:|:-------------------------------------------------------------:|
| login         | login:(id),(passwd)     | SUCCESS/FAILED                    | Connection refused when there's no such user or wrong answer. |
| sign in       | signin:(id),(passwd)    | SUCCESS/FAILED                    |                                                               |
| group chat    | chat:(group),(content)  | chat:(from),(content)                    |                                       |
| joined groups | grouplist:              | grouplist:(group1),(group2)...    |                                                               |
| group members | member:(group)          | member:(time),(user1),(user2),... |                                                               |
| join a group  | join:(group)            | SUCCESS/FAILED                    |                                                               |
| make a group  | create:(group)          | SUCCESS/FAILED                    |                                                               |
| update focus time |updatetime:(time)|SUCCESS/FAILED||
|user focus time|focus:|focus:(time)||
|attendance|attendance:(month)|attendance:0,1,1,1,1,0,1...| 1 for attended, 0 for not attended|