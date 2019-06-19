пример: https://developer-archive.leapmotion.com/documentation/cpp/devguide/Sample_Tutorial.html

``` cpp
void SampleListener::onFrame(const Controller& controller) {
    const Frame frame = controller.frame();
    std::cout << "Frame id: " << frame.id()
          << ", timestamp: " << frame.timestamp()
          << ", hands: " << frame.hands().count()
          << ", fingers: " << frame.fingers().count();
}
```

1. Написать программу, которая выводит число пальцев которое пользователь должен показать и проверяет, что он это сделал правильно.
1. Написать программу, которая записывает в файл данные о времени нажатия клавиш клавиатуры и данные о положении пальцев от контроллера. Потом сравнить, насколько точно соответствуют данные от контроллера данным от клавиатуры и можно ли их как-то сопоставить.


