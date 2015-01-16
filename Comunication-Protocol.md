`
***
|CommandId|UserId |Data   |
***
|2 Bytes  |2 Bytes|n Bytes|
***
CommandId : 
1. Registration         | Data => UserName(20 Bytes), Password (10 Bytes)
2. Connection           | Data => UserName(20 Bytes), Password (10 Bytes)
3. Move                 | Data => [float(4 bytes), float(4 bytes), float(4 bytes)]
4. Fire                 | Data => [ArmsId(2 bytes), float(4 bytes), float(4 bytes), float(4 bytes)]
5. ChangeConfiguration  | Data => [ParamsId(2 bytes) , data (n bytes)]
6. Action               | Data => [ActionId(2 bytes), ObjectId(2 bytes)]
7. RegistrationResponse | Data => [true/false (1 bytes)]
8. ConnectionResponse   | Data => [true/false (1 bytes)]

`

