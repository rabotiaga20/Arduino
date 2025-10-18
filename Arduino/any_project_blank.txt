// 🔸 БІБЛІОТЕКИ 🔸
// #include <назва_бібліотеки> (прописується на горі документу)

// 🔸 ПСЕВДОНІМИ 🔸
// #define pin_SOMETHING 4

// 🔸 ЗМІННІ 🔸
// int box_int = 140;

// 🔸 ФУНКЦІЇ 🔸
// void fn_test() {}

// 🔸 НАЛАШТУВАННЯ 🔸
void setup()
{
    Serial.begin(9600);
    // pinMode(pin_BUZZER, OUTPUT);
}

//////////////////////////////////////////////////////////////////
// 🔸 ГОЛОВНИЙ ЦИКЛ 🔸
void loop()
{
    delay(5000);
    Serial.println("🔸 test message");
}
