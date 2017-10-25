## Классная работа

1. Desktop/Java/ClassWorks/
2. Компиляция javac Program.java
3. Запуск java Program


* /Task1

Выполнить разворот массива.

```JAVA
class Program {
	public static void main(String args[]) {
		int array[] = {1, 6, 3, -1, 2, 4, 7, 8};

		// ...

		for (int i = 0; i < 8; i++) {
			System.out.print(array[i] + " ");
		}
	}
}
```

* /Task2

```
Вы создаете массив из 10 чисел.
Пользователь вводит число, вы должны добавить его в конец массива.
[ ] [ ] [ ] [ ] [ ] [ ]
 0   1   2   3   4   5

 пользователь ввел 11

 [11] [ ] [ ] [ ] [ ] [ ]

 пользователь ввел 15

 [11] [15] [ ] [ ] [ ] [ ]
 ```

 * /Task3

Написать процедуру, которая выводит на экран массив в обратном порядке. 

* /Task4

Написать функцию, которая находит минимальный элемент в массиве и возвращает его значение.

* /Task5

Реализовать методо средних прямоугольников

* /Task6

Реализовать и проверить функции:

```JAVA
public static boolean isLetter(char c) {
        return false;
    }

    public static boolean isDigit(char c) {
        return false;
    }

    // ['2','3','1','6'] -> 2316
    public static int parseNumber(char digits[]) {
        return -1;
    }
    
    // '1' -> 1
    // '8' -> 8
    public static int convertToIntFromDigit(char c) {
        return -1;
    }
```


* /Task7

```
Создать папку Tasks7, скопировать туда мой код.
Реализовать сокращение дроби.
Сделать конструктор для дроби, который не позволяет класть b = 0.
```

* /Task8

```
Создать папку Task8, скопировать туда 21 TV.
У класса TV создать метод, который позволит вывести название программы, которая идет в текущий момент по номеру канала.

class TV {
    void switch(int channelNumber) {
        ...
    }
}
```
