#define CH_11 23
#define CH_12 13
#define CH_13 3
#define CH_14 21
#define CH_15 19
#define CH_16 22
#define CH_17 1

#define CH_21 33
#define CH_22 32
#define CH_23 27
#define CH_24 14
#define CH_25 12
#define CH_26 25
#define CH_27 26

#define CH_31 5
#define CH_32 18
#define CH_33 4
#define CH_34 2
#define CH_35 15
#define CH_36 17
#define CH_37 16


int d = 9960;


void setup() {
pinMode(CH_11, OUTPUT);
pinMode(CH_12, OUTPUT);
pinMode(CH_13, OUTPUT);
pinMode(CH_14, OUTPUT);
pinMode(CH_15, OUTPUT);
pinMode(CH_16, OUTPUT);
pinMode(CH_17, OUTPUT);

pinMode(CH_21, OUTPUT);
pinMode(CH_22, OUTPUT);
pinMode(CH_23, OUTPUT);
pinMode(CH_24, OUTPUT);
pinMode(CH_25, OUTPUT);
pinMode(CH_26, OUTPUT);
pinMode(CH_27, OUTPUT);

pinMode(CH_31, OUTPUT);
pinMode(CH_32, OUTPUT);
pinMode(CH_33, OUTPUT);
pinMode(CH_34, OUTPUT);
pinMode(CH_35, OUTPUT);
pinMode(CH_36, OUTPUT);
pinMode(CH_37, OUTPUT);

}


  void cikl() {

  SIM31();  //1
  
  delayMicroseconds(d);
  
  SIM32();  //2
  
  delayMicroseconds(d);
  
  SIM33();  //3
  
  delayMicroseconds(d);
  
  SIM34();  //4
  
  delayMicroseconds(d);
  
  SIM35();  //5
  
  delayMicroseconds(d);
  
  SIM36(); //6
 
  delayMicroseconds(d);
  
  SIM37();  //7
  
  delayMicroseconds(d);

  SIM38();  //8

  delayMicroseconds(d);
  
  SIM39();  //9
  
  delayMicroseconds(d);
  }


void cikl2(){

  cikl(); // 1...9
     
  // 10
  SIM21();
  SIM30();
  
  delayMicroseconds(d);
  
  cikl();
   
  // 20
  SIM22();
  SIM30();
  
  delayMicroseconds(d);
    
  cikl();
   
  // 30
  SIM23();
  SIM30();
  
  delayMicroseconds(d);
  
  cikl();
   
  // 40
  SIM24();
  SIM30();
  
  delayMicroseconds(d);
    
  cikl();
   
  // 50
  SIM25();
  SIM30();
  
  delayMicroseconds(d);
  
  cikl();
   
  // 60
  SIM26();
  SIM30();
  
  delayMicroseconds(d);
    
  cikl();
   
  // 70
  SIM27();
  SIM30();
  
  delayMicroseconds(d);
    
  cikl();
   
  // 80
  SIM28();
  SIM30();
  
  delayMicroseconds(d);
    
  cikl();
   
  // 90
  SIM29();
  SIM30();
  
  delayMicroseconds(d);
  
  cikl();
   
  // 00
  SIM20();
  SIM30();
  

}

void loop()
{ 
  // 000
  SIM10();
  SIM20();
  SIM30();
  
  delayMicroseconds(d);
  
  cikl2();
  SIM11();
  
  delayMicroseconds(d);
    
  cikl2();
  SIM12();
  
  delayMicroseconds(d);
  
  cikl2();
  SIM13();
  
  delayMicroseconds(d);
    
  cikl2();
  SIM14();
  
  delayMicroseconds(d);
  
  cikl2();
  SIM15();
  
  delayMicroseconds(d);
  
  cikl2();
  SIM16();
  
  delayMicroseconds(d);
  
  cikl2();
  SIM17();
  
  delayMicroseconds(d);
  
  cikl2();
  SIM18();
  
  delayMicroseconds(d);
  
  cikl2();
  SIM19();
  
  cikl2();
  
  
}

void SIM11()
{
  digitalWrite(CH_11, 0);
  digitalWrite(CH_12, 1);
  digitalWrite(CH_13, 1);
  digitalWrite(CH_14, 0);
  digitalWrite(CH_15, 0);
  digitalWrite(CH_16, 0);
  digitalWrite(CH_17, 0);
}

void SIM21()
{
  digitalWrite(CH_21, 0);
  digitalWrite(CH_22, 1);
  digitalWrite(CH_23, 1);
  digitalWrite(CH_24, 0);
  digitalWrite(CH_25, 0);
  digitalWrite(CH_26, 0);
  digitalWrite(CH_27, 0);
}

void SIM31()
{
  digitalWrite(CH_31, 0);
  digitalWrite(CH_32, 1);
  digitalWrite(CH_33, 1);
  digitalWrite(CH_34, 0);
  digitalWrite(CH_35, 0);
  digitalWrite(CH_36, 0);
  digitalWrite(CH_37, 0);
}

void SIM12()
{
  digitalWrite(CH_11, 1);
  digitalWrite(CH_12, 1);
  digitalWrite(CH_13, 0);
  digitalWrite(CH_14, 1);
  digitalWrite(CH_15, 1);
  digitalWrite(CH_16, 0);
  digitalWrite(CH_17, 1);
}

void SIM22()
{
  digitalWrite(CH_21, 1);
  digitalWrite(CH_22, 1);
  digitalWrite(CH_23, 0);
  digitalWrite(CH_24, 1);
  digitalWrite(CH_25, 1);
  digitalWrite(CH_26, 0);
  digitalWrite(CH_27, 1);
}

void SIM32()
{
  digitalWrite(CH_31, 1);
  digitalWrite(CH_32, 1);
  digitalWrite(CH_33, 0);
  digitalWrite(CH_34, 1);
  digitalWrite(CH_35, 1);
  digitalWrite(CH_36, 0);
  digitalWrite(CH_37, 1);
}

void SIM13()
{
  digitalWrite(CH_11, 1);
  digitalWrite(CH_12, 1);
  digitalWrite(CH_13, 1);
  digitalWrite(CH_14, 1);
  digitalWrite(CH_15, 0);
  digitalWrite(CH_16, 0);
  digitalWrite(CH_17, 1);
}

void SIM23()
{
  digitalWrite(CH_21, 1);
  digitalWrite(CH_22, 1);
  digitalWrite(CH_23, 1);
  digitalWrite(CH_24, 1);
  digitalWrite(CH_25, 0);
  digitalWrite(CH_26, 0);
  digitalWrite(CH_27, 1);
}

void SIM33()
{
  digitalWrite(CH_31, 1);
  digitalWrite(CH_32, 1);
  digitalWrite(CH_33, 1);
  digitalWrite(CH_34, 1);
  digitalWrite(CH_35, 0);
  digitalWrite(CH_36, 0);
  digitalWrite(CH_37, 1);
}

void SIM14()
{
  digitalWrite(CH_11, 0);
  digitalWrite(CH_12, 1);
  digitalWrite(CH_13, 1);
  digitalWrite(CH_14, 0);
  digitalWrite(CH_15, 0);
  digitalWrite(CH_16, 1);
  digitalWrite(CH_17, 1);
}

void SIM24()
{
  digitalWrite(CH_21, 0);
  digitalWrite(CH_22, 1);
  digitalWrite(CH_23, 1);
  digitalWrite(CH_24, 0);
  digitalWrite(CH_25, 0);
  digitalWrite(CH_26, 1);
  digitalWrite(CH_27, 1);
}

void SIM34()
{
  digitalWrite(CH_31, 0);
  digitalWrite(CH_32, 1);
  digitalWrite(CH_33, 1);
  digitalWrite(CH_34, 0);
  digitalWrite(CH_35, 0);
  digitalWrite(CH_36, 1);
  digitalWrite(CH_37, 1);
}

void SIM15()
{
  digitalWrite(CH_11, 1);
  digitalWrite(CH_12, 0);
  digitalWrite(CH_13, 1);
  digitalWrite(CH_14, 1);
  digitalWrite(CH_15, 0);
  digitalWrite(CH_16, 1);
  digitalWrite(CH_17, 1);
}

void SIM25()
{
  digitalWrite(CH_21, 1);
  digitalWrite(CH_22, 0);
  digitalWrite(CH_23, 1);
  digitalWrite(CH_24, 1);
  digitalWrite(CH_25, 0);
  digitalWrite(CH_26, 1);
  digitalWrite(CH_27, 1);
}

void SIM35()
{
  digitalWrite(CH_31, 1);
  digitalWrite(CH_32, 0);
  digitalWrite(CH_33, 1);
  digitalWrite(CH_34, 1);
  digitalWrite(CH_35, 0);
  digitalWrite(CH_36, 1);
  digitalWrite(CH_37, 1);
}

void SIM16()
{
  digitalWrite(CH_11, 1);
  digitalWrite(CH_12, 0);
  digitalWrite(CH_13, 1);
  digitalWrite(CH_14, 1);
  digitalWrite(CH_15, 1);
  digitalWrite(CH_16, 1);
  digitalWrite(CH_17, 1);
}

void SIM26()
{
  digitalWrite(CH_21, 1);
  digitalWrite(CH_22, 0);
  digitalWrite(CH_23, 1);
  digitalWrite(CH_24, 1);
  digitalWrite(CH_25, 1);
  digitalWrite(CH_26, 1);
  digitalWrite(CH_27, 1);
}

void SIM36()
{
  digitalWrite(CH_31, 1);
  digitalWrite(CH_32, 0);
  digitalWrite(CH_33, 1);
  digitalWrite(CH_34, 1);
  digitalWrite(CH_35, 1);
  digitalWrite(CH_36, 1);
  digitalWrite(CH_37, 1);
}

void SIM17()
{
  digitalWrite(CH_11, 1);
  digitalWrite(CH_12, 1);
  digitalWrite(CH_13, 1);
  digitalWrite(CH_14, 0);
  digitalWrite(CH_15, 0);
  digitalWrite(CH_16, 0);
  digitalWrite(CH_17, 0);
}

void SIM27()
{
  digitalWrite(CH_21, 1);
  digitalWrite(CH_22, 1);
  digitalWrite(CH_23, 1);
  digitalWrite(CH_24, 0);
  digitalWrite(CH_25, 0);
  digitalWrite(CH_26, 0);
  digitalWrite(CH_27, 0);
}

void SIM37()
{
  digitalWrite(CH_31, 1);
  digitalWrite(CH_32, 1);
  digitalWrite(CH_33, 1);
  digitalWrite(CH_34, 0);
  digitalWrite(CH_35, 0);
  digitalWrite(CH_36, 0);
  digitalWrite(CH_37, 0);
}

void SIM18()
{
  digitalWrite(CH_11, 1);
  digitalWrite(CH_12, 1);
  digitalWrite(CH_13, 1);
  digitalWrite(CH_14, 1);
  digitalWrite(CH_15, 1);
  digitalWrite(CH_16, 1);
  digitalWrite(CH_17, 1);
}

void SIM28()
{
  digitalWrite(CH_21, 1);
  digitalWrite(CH_22, 1);
  digitalWrite(CH_23, 1);
  digitalWrite(CH_24, 1);
  digitalWrite(CH_25, 1);
  digitalWrite(CH_26, 1);
  digitalWrite(CH_27, 1);
}

void SIM38()
{
  digitalWrite(CH_31, 1);
  digitalWrite(CH_32, 1);
  digitalWrite(CH_33, 1);
  digitalWrite(CH_34, 1);
  digitalWrite(CH_35, 1);
  digitalWrite(CH_36, 1);
  digitalWrite(CH_37, 1);
}

void SIM19()
{
  digitalWrite(CH_11, 1);
  digitalWrite(CH_12, 1);
  digitalWrite(CH_13, 1);
  digitalWrite(CH_14, 1);
  digitalWrite(CH_15, 0);
  digitalWrite(CH_16, 1);
  digitalWrite(CH_17, 1);
}

void SIM29()
{
  digitalWrite(CH_21, 1);
  digitalWrite(CH_22, 1);
  digitalWrite(CH_23, 1);
  digitalWrite(CH_24, 1);
  digitalWrite(CH_25, 0);
  digitalWrite(CH_26, 1);
  digitalWrite(CH_27, 1);
}

void SIM39()
{
  digitalWrite(CH_31, 1);
  digitalWrite(CH_32, 1);
  digitalWrite(CH_33, 1);
  digitalWrite(CH_34, 1);
  digitalWrite(CH_35, 0);
  digitalWrite(CH_36, 1);
  digitalWrite(CH_37, 1);
}

void SIM10()
{
  digitalWrite(CH_11, 1);
  digitalWrite(CH_12, 1);
  digitalWrite(CH_13, 1);
  digitalWrite(CH_14, 1);
  digitalWrite(CH_15, 1);
  digitalWrite(CH_16, 1);
  digitalWrite(CH_17, 0);
}

void SIM20()
{
  digitalWrite(CH_21, 1);
  digitalWrite(CH_22, 1);
  digitalWrite(CH_23, 1);
  digitalWrite(CH_24, 1);
  digitalWrite(CH_25, 1);
  digitalWrite(CH_26, 1);
  digitalWrite(CH_27, 0);
}

void SIM30()
{
  digitalWrite(CH_31, 1);
  digitalWrite(CH_32, 1);
  digitalWrite(CH_33, 1);
  digitalWrite(CH_34, 1);
  digitalWrite(CH_35, 1);
  digitalWrite(CH_36, 1);
  digitalWrite(CH_37, 0);
}
