# Домашнее задание к работе 17
## Условие задачи
Проведите вычислительный эксперимент по одному из вариантов (пример протокола):
1) сравнение простых сортировок (выбором, пузырьковая, коктельная, вставками) для различных размеров выборок  100, 1000, 10000 значений

2) сравнение простых сортировок (выбором, пузырьковая, коктельная, вставками) для различных типов данных - int, long, float, double, long double  при фиксированном размере элементов массива

3) сравнение быстрых сортировок (Шелла, быстрая Хоара и слиянием) с функцией стандартной библиотеки sort()  для различных размеров выборок  1000, 10000 целочисленных значений

4) оценка влияния выбора шага на скорость сортировки Шелла для фиксированного размера выборки (Рассмотреть выбор шага для следующих случаев:

первоначально используемая Шеллом последовательность длин промежутков: { d1=N/2, d1=d1/2, ... dk=1} 

предложенная Хиббардом последовательность: 2N-1 

предложенная Седжвиком последовательность:  ;

предложенная Праттом последовательность: ; 

эмпирическая последовательность Марцина Циура  { d={1,4,10,23,57,132,301,701,1750}}; 

эмпирическая последовательность, основанная на числах Фибоначчи.

5) оценка влияния расстояния между сравниваемыми элементами на скорость сортировки расческой для фиксированного размера выборки
## 1. Алгоритм и блок-схема
## Алгоритм
 1. Начало.
2. Инициализируем массив short_arr[2];
3. printf("размер типа данных short int в байтах: %ld\n", (char*)(&short_arr[1]) - (char*)(&short_arr[0]));
4. Возвращаем 0;
5. Конец.
   
### Блок-схема
- <img width="378" height="608" alt="image" src="https://github.com/user-attachments/assets/20f37198-4e5f-45be-952f-307b1dd35aa1" /> 
- <img width="335" height="930" alt="image" src="https://github.com/user-attachments/assets/b87b4fb3-355b-4c10-b78f-8bb8a08eab64" />
- <img width="636" height="943" alt="image" src="https://github.com/user-attachments/assets/4a1342b4-73f1-47df-a75c-d3c2d729b76e" />
- <img width="276" height="168" alt="image" src="https://github.com/user-attachments/assets/de00abcb-ed0b-420c-9d19-67245bd4e971" />









## 2. Реализация программы

```
#define _CRT_SECURE_NO_WARNINGS
#define _USE_MATH_DEFINES
#include <locale.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h> 
#include <conio.h>
#include <math.h>
#include <time.h>

int main() {
    setlocale(LC_ALL, "RUS");
    int sizes[] = { 100, 1000, 10000 };
    int test_count = 3;
    int i, j, k, temp, min_idx, key;
    clock_t start, end;

    printf("Сравнение 4 сортировок\n");
    printf("======================\n\n");

    printf("размер | Пузырьком | Выбором | Коктейль | Вставками\n");
    printf("-------+----------+---------+--------+----------\n");

    for (k = 0; k < test_count; k++) {
        int n = sizes[k];
        int* arr1 = malloc(n * sizeof(int));
        int* arr2 = malloc(n * sizeof(int));
        int* arr3 = malloc(n * sizeof(int));
        int* arr4 = malloc(n * sizeof(int));

        srand(time(NULL) + k);
        for (i = 0; i < n; i++) {
            int num = rand() % 10000;
            arr1[i] = num;
            arr2[i] = num;
            arr3[i] = num;
            arr4[i] = num;
        }

        printf("%6d |", n);

       
        start = clock();
        for (i = 0; i < n - 1; i++) {
            for (j = 0; j < n - 1 - i; j++) {
                if (arr1[j] > arr1[j + 1]) {
                    temp = arr1[j];
                    arr1[j] = arr1[j + 1];
                    arr1[j + 1] = temp;
                }
            }
        }
        end = clock();
        printf(" %7.3f  |", (double)(end - start) / CLOCKS_PER_SEC);

       
        start = clock();
        for (i = 0; i < n - 1; i++) {
            min_idx = i;
            for (j = i + 1; j < n; j++) {
                if (arr2[j] < arr2[min_idx]) {
                    min_idx = j;
                }
            }
            if (min_idx != i) {
                temp = arr2[i];
                arr2[i] = arr2[min_idx];
                arr2[min_idx] = temp;
            }
        }
        end = clock();
        printf(" %7.3f  |", (double)(end - start) / CLOCKS_PER_SEC);

        
        start = clock();
        int swapped = 1;
        int start_idx = 0;
        int end_idx = n - 1;

        while (swapped) {
            swapped = 0;


            for (i = start_idx; i < end_idx; i++) {
                if (arr3[i] > arr3[i + 1]) {
                    temp = arr3[i];
                    arr3[i] = arr3[i + 1];
                    arr3[i + 1] = temp;
                    swapped = 1;
                }
            }

            if (!swapped) break;

            swapped = 0;
            end_idx--;


            for (i = end_idx - 1; i >= start_idx; i--) {
                if (arr3[i] > arr3[i + 1]) {
                    temp = arr3[i];
                    arr3[i] = arr3[i + 1];
                    arr3[i + 1] = temp;
                    swapped = 1;
                }
            }

            start_idx++;
        }
        end = clock();
        printf(" %6.3f |", (double)(end - start) / CLOCKS_PER_SEC);

        
        start = clock();
        for (i = 1; i < n; i++) {
            key = arr4[i];
            j = i - 1;
            while (j >= 0 && arr4[j] > key) {
                arr4[j + 1] = arr4[j];
                j--;
            }
            arr4[j + 1] = key;
        }
        end = clock();
        printf(" %7.3f\n", (double)(end - start) / CLOCKS_PER_SEC);

        free(arr1);
        free(arr2);
        free(arr3);
        free(arr4);
    }

    printf("\nИтоги:\n");
    printf("1. Пузырьком-самая медленная\n");
    printf("2. Коктейль чуть быстрее пузырька\n");
    printf("3. Выбором-средняя скорость\n");
    printf("4. Вставками-быстрее всех\n");

    return 0;
}

```


## 3. Результаты работы программы
<img width="654" height="334" alt="image" src="https://github.com/user-attachments/assets/dd81df7b-d4d3-49a4-a919-bf779fe6a7d2" />



