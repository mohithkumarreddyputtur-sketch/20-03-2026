#include <LiquidCrystal.h>

LiquidCrystal lcd(10,11,12,13,A0,A1);

// Button pins
const int btn1 = 2;
const int btn2 = 3;
const int btn3 = 4;
const int btn4 = 5;
const int enterBtn = 6;

// Outputs
const int greenLED = 7;
const int redLED = 8;
const int buzzer = 9;

// Password = 1230
int password[4] = {1,2,3,0};
int input[4];
int index = 0;

// -------- SETUP --------
void setup()
{
  lcd.begin(16,2);
  Serial.begin(9600);

  pinMode(btn1, INPUT_PULLUP);
  pinMode(btn2, INPUT_PULLUP);
  pinMode(btn3, INPUT_PULLUP);
  pinMode(btn4, INPUT_PULLUP);
  pinMode(enterBtn, INPUT_PULLUP);

  pinMode(greenLED, OUTPUT);
  pinMode(redLED, OUTPUT);
  pinMode(buzzer, OUTPUT);

  noTone(buzzer);

  lcd.print("Enter Password");
  lcd.setCursor(0,1);
}

// -------- LOOP --------
void loop()
{
  noTone(buzzer); // ensure silent while typing

  if (readButton(btn1)) {
    storeInput(1);
  }

  if (readButton(btn2)) {
    storeInput(2);
  }

  if (readButton(btn3)) {
    storeInput(3);
  }

  if (readButton(btn4)) {
    storeInput(0);   // 4th button = 0
  }

  if (readButton(enterBtn)) {
    checkPassword();
    delay(300);
    resetSystem();
  }
}

// -------- BUTTON READ (DEBOUNCE) --------
bool readButton(int pin)
{
  if (digitalRead(pin) == LOW) {
    delay(50); // debounce
    if (digitalRead(pin) == LOW) {
      while (digitalRead(pin) == LOW); // wait release
      delay(50);
      return true;
    }
  }
  return false;
}

// -------- STORE INPUT --------
void storeInput(int value)
{
  if (index < 4) {
    input[index++] = value;
    lcd.print("*");   // hide password
  }
}

// -------- CHECK PASSWORD --------
void checkPassword()
{
  int correct = 1;

  // show entered password in Serial
  Serial.print("Entered: ");
  for(int i=0;i<4;i++){
    Serial.print(input[i]);
  }
  Serial.println();

  for(int i=0;i<4;i++){
    if(input[i] != password[i]){
      correct = 0;
      break;
    }
  }

  lcd.clear();

  if (correct) {
    lcd.print("Door Open");
    digitalWrite(greenLED, HIGH);
    digitalWrite(redLED, LOW);

    // short beep
    tone(buzzer, 1000);
    delay(200);
    noTone(buzzer);

    Serial.println("ACCESS_GRANTED");
  }
  else {
    lcd.print("Wrong Password");
    digitalWrite(redLED, HIGH);
    digitalWrite(greenLED, LOW);

    // long beep
    tone(buzzer, 1000);
    delay(3000);
    noTone(buzzer);

    Serial.println("WRONG_PASSWORD");
  }
}

// -------- RESET --------
void resetSystem()
{
  index = 0;

  lcd.clear();
  lcd.print("Enter Password");
  lcd.setCursor(0,1);

  digitalWrite(greenLED, LOW);
  digitalWrite(redLED, LOW);

  noTone(buzzer);
}
