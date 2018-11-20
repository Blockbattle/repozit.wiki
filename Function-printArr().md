Функция для вывода успеваемости.

Вычисляет средний балл.

void printArr(int n, int m, int* arr[]){
	
    for (int i = 0; i < n; i++)
	{
		
            int k = 0;

		for (int j = 0; j < m; j++)
		{
			k += arr[i][j];
			printf("%d ", arr[i][j]);
		}

		double sr = double(k) / m;
		printf("(Средний балл: %.1f)\n", sr);
	}
}