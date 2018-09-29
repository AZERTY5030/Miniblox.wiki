located in
MINIBLOXGAME.cs

bool useIndependantInputs = 0
on every frame it calls ByteKeyUpdate()

bool useIndependantInputs = 1
on every frame it calls keyMethod()

PLEASE OVERRIDE keyMethod() WHEN UII = 1 OR ELSE "no arguements passed" WILL APPEAR IN THE CONSOLE!