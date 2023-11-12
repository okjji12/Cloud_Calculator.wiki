My own Protocol for Response / Request

<Command>
ADD - Execute add operation on two integers received from the client
SUB - Execute subtraction operation on two integers received from the client
MUL - Execute multiplication operation on two integers received from the client
DIV - Execute division operation on two integers received from the client

<Response>
401 variable type
- Error occurred when the expression contains non integer elements
402 too many
- Error occurred When there are more than three arguments in the expression
403 div zero
- Error occurred When the expression contains operation divided by zero
404 too little
- Error occurred When there are less than three arguments in the equation
405 undef err
- Errors other than defined errors occurred in the expression sent by client
200 ok
- When the calculation was completed successfully by determining that the correct expression has been sent by client
