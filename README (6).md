# Лабораторна робота №6 (Варіант 6)

Студент: Воробій В. А.  
Група: ІСТ-21/1

---

## Завдання 1 (Варіант 6)

Створити шаблонну функцію для знаходження середнього арифметичного елементів масиву.

```cpp
#include <iostream>
#include <windows.h>

using namespace std;

// шаблонна функція: середнє арифметичне елементів масиву
template <class T>
double average(const T* arr, int size)
{
    double sum = 0.0;
    for (int i = 0; i < size; i++)
        sum += arr[i];
    return sum / size;
}

template <class T>
void process(const char* type)
{
    int size;
    cout << "Кількість елементів (" << type << "): ";
    if (!(cin >> size) || size <= 0)
    {
        cout << "Помилка: некоректна кількість" << endl;
        return;
    }

    T* arr = new T[size];
    cout << "Елементи масиву: ";
    for (int i = 0; i < size; i++)
        cin >> arr[i];

    if (cin)
        cout << "Середнє арифметичне = " << average(arr, size) << endl;
    else
        cout << "Помилка: некоректний елемент" << endl;

    delete[] arr;
}

int main()
{
    SetConsoleOutputCP(1251);
    SetConsoleCP(1251);

    process<int>("int");
    process<double>("double");

    return 0;
}
```

Набір даних 1

```text
Кількість елементів (int): 5
Елементи масиву: 4 8 15 16 23
Середнє арифметичне = 13.2
Кількість елементів (double): 4
Елементи масиву: 2.5 3.5 -1 7
Середнє арифметичне = 3
```

Набір даних 2

```text
Кількість елементів (int): 4
Елементи масиву: -3 10 7 1
Середнє арифметичне = 3.75
Кількість елементів (double): 3
Елементи масиву: 1.2 4.8 9.3
Середнє арифметичне = 5.1
```

## Завдання 2 (Варіант 6)

Створити шаблонний клас для перетворення масивів з типу int в char.

```cpp
#include <iostream>
#include <windows.h>

using namespace std;

// шаблонний клас: перетворення масиву з одного типу в інший
template <class From, class To>
class ArrayConverter
{
private:
    int size;
    From* source;
    To* result;

public:
    ArrayConverter(int n) : size(n), source(new From[n]), result(new To[n]) {}

    ~ArrayConverter()
    {
        delete[] source;
        delete[] result;
    }

    // копіювання заборонене, бо клас володіє пам'яттю
    ArrayConverter(const ArrayConverter&) = delete;
    ArrayConverter& operator=(const ArrayConverter&) = delete;

    bool input()
    {
        for (int i = 0; i < size; i++)
        {
            // допускаються коди друкованих символів ASCII
            if (!(cin >> source[i]) || source[i] < 32 || source[i] > 126)
                return false;
        }
        return true;
    }

    void convert()
    {
        for (int i = 0; i < size; i++)
            result[i] = static_cast<To>(source[i]);
    }

    void show() const
    {
        cout << "Масив int:  ";
        for (int i = 0; i < size; i++)
            cout << source[i] << " ";
        cout << endl << "Масив char: ";
        for (int i = 0; i < size; i++)
            cout << result[i] << " ";
        cout << endl;
    }
};

int main()
{
    SetConsoleOutputCP(1251);
    SetConsoleCP(1251);

    int size;
    cout << "Кількість елементів: ";
    if (!(cin >> size) || size <= 0)
    {
        cout << "Помилка: некоректна кількість" << endl;
        return 1;
    }

    ArrayConverter<int, char> converter(size);

    cout << "Коди символів (32-126): ";
    if (!converter.input())
    {
        cout << "Помилка: некоректний код" << endl;
        return 1;
    }

    converter.convert();
    converter.show();

    return 0;
}
```

Набір даних 1

```text
Кількість елементів: 5
Коди символів (32-126): 72 101 108 108 111
Масив int:  72 101 108 108 111 
Масив char: H e l l o 
```

Набір даних 2

```text
Кількість елементів: 6
Коди символів (32-126): 65 66 67 49 50 51
Масив int:  65 66 67 49 50 51 
Масив char: A B C 1 2 3 
```

Висновки
В ході виконання лабораторної роботи було створено шаблонну функцію для знаходження середнього арифметичного елементів масивів різних типів та шаблонний клас для перетворення масивів з типу int в char
