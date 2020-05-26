entero son 4 bytes. 
byte 1 byte. 

***
conversión de tipo int a float. 

llamadas tipo cast. 

EJ: 

float f = 1.0f;

int i =(int)f;

***
Hay tipos que no son compatibles. 

string s ="1";

int i = (int)s;

Entonces necesitamos otro mecanismo para convertir un string a un numero. 

string s = "1";

int i = Convert.ToInt32(s);

int j = int.Parse(s);


 recordar que : 

byte 1 byte

short 2 bytes

integer 4 bytes 

long 8 bytes

***
Aquí algunos método de conversión: 

ToByte()

ToInt16()

ToInt32()

ToInt64()

