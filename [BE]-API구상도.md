0409 updated

[목 API](http://15.164.28.20:8080/swagger-ui.html#/)


---
0408 updated

| Feature                           | Request                                                  | Response                                                     |
| --------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------ |
| add new                           | POST /cards<br />title={title}&content={content}         | {"result" : "true", "errorMessage" : null}<br />{"result" : "false", "errorMessage" : "잘못된 요청입니다."} |
| remove                            | DELETE /cards/{cardId}                                   | {"result" : "true", "errorMessage" : null}<br />{"result" : "false", "errorMessage" : "잘못된 요청입니다."} |
| edit content                      | PUT /cards/{cardId}<br />title={title}&content={content} | {"result" : "true", "errorMessage" : null}<br />{"result" : "false", "errorMessage" : "잘못된 요청입니다."} |
| show card content                 | GET /cards/{cardId}                                      | {"result" : "true", "data" : }                               |
| show cards list (제목만? 본문도?) | GET /cards                                               | {"result" : "true", "data" : [{"cardId" : 1, "user_name" : "조승우", "title" : "제목입니다." , "content" : "내용입니다.", "category" : "To Do"}, {"cardId" : 2, "user_name" : "조승우", "title" : "제목입니다.(2)" , "content" : "내용입니다.(2)", "category" : "Doing"}, {"cardId" : 3, "user_name" : "조승우", "title" : "제목입니다.(3)" , "content" : "내용입니다.(3)", "category" : "Done"}]} 카테고리별로 card 순서대로 담아서 리턴 |
| move within column                | PUT /cards/                                              | {"result" : "true", "errorMessage" : null}<br />{"result" : "false", "errorMessage" : "잘못된 요청입니다."} |
| move to a different column        |                                                          | {"result" : "true", "errorMessage" : null}<br />{"result" : "false", "errorMessage" : "잘못된 요청입니다."} |

map 으로 만들어서 json리턴

