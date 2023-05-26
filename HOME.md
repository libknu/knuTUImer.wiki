
# Protocols for server client communication


|      Feat     |   Request from client   |          ACK from server          |                            Remarks                            |
|:-------------:|:-----------------------:|:---------------------------------:|:-------------------------------------------------------------:|
| login         | login:(id),(passwd)     | SUCCESS/FAILED                    | Connection refused when there's no such user or wrong answer. |
| sign in       | signin:(id),(passwd)    | SUCCESS/FAILED                    |                                                               |
| private chat  | pchat:(user),(content)  |                                   | no return from server                                         |
| group chat    | gchat:(group),(content) |                                   | no return from server                                         |
| joined groups | grouplist:              | grouplist:(group1),(group2)...    |                                                               |
| group members | member:(group)          | member:(time),(user1),(user2),... |                                                               |
| join a group  | join:(group)            | SUCCESS/FAILED                    |                                                               |
| make a group  | create:(group)          | SUCCESS/FAILED                    |                                                               |
