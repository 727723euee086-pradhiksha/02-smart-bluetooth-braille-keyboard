# 02-smart-bluetooth-braille-keyboard
My 2 projects for Mahathi Infotech - 1. IoT-Based Microplastics Detection System 2. Smart Bluetooth Braille Keyboard for Visually Impaired People
#include <BleKeyboard.h>

BleKeyboard bleKeyboard("Braille Keyboard", "Pradhiksha", 100);

int dotPins[6] = {13, 12, 14, 27, 26, 25};
int sendPin = 33;
int spacePin = 32;

char getLetter(int p) {
  switch(p) {
    case 1: return 'a';
    case 3: return 'b';
    case 9: return 'c';
    case 25: return 'd';
    case 17: return 'e';
    case 11: return 'f';
    case 27: return 'g';
    case 19: return 'h';
    case 10: return 'i';
    case 26: return 'j';
    case 5: return 'k';
    case 7: return 'l';
    case 13: return 'm';
    case 29: return 'n';
    case 21: return 'o';
    case 15: return 'p';
    case 31: return 'q';
    case 23: return 'r';
    case 14: return 's';
    case 30: return 't';
    case 37: return 'u';
    case 39: return 'v';
    case 58: return 'w';
    case 45: return 'x';
    case 61: return 'y';
    case 53: return 'z';
    default: return 0;
  }
}

void setup() {
  for(int i=0;i<6;i++) pinMode(dotPins[i], INPUT_PULLUP);
  pinMode(sendPin, INPUT_PULLUP);
  pinMode(spacePin, INPUT_PULLUP);
  bleKeyboard.begin();
}

void loop() {
  if(!bleKeyboard.isConnected()) return;

  if(digitalRead(spacePin)==LOW) {
    bleKeyboard.write(' ');
    delay(300);
    return;
  }

  if(digitalRead(sendPin)==LOW) {
    int pattern = 0;
    for(int i=0;i<6;i++) {
      if(digitalRead(dotPins[i])==LOW) pattern |= (1<<i);
    }
    char c = getLetter(pattern);
    if(c) bleKeyboard.write(c);
    delay(300);
  }
}
