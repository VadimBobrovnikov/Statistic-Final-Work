# Statistic-Final-Work

Для работы использовался датасет "Global YouTube Statistics.csv"

## Описание датасета:
rank: Position of the YouTube channel based on the number of subscribers

Youtuber: Name of the YouTube channel

subscribers: Number of subscribers to the channel

video views: Total views across all videos on the channel

category: Category or niche of the channel

Title: Title of the YouTube channel

uploads: Total number of videos uploaded on the channel

Country: Country where the YouTube channel originates

Abbreviation: Abbreviation of the country

channel_type: Type of the YouTube channel (e.g., individual, brand)

video_views_rank: Ranking of the channel based on total video views

country_rank: Ranking of the channel based on the number of subscribers within its country

channel_type_rank: Ranking of the channel based on its type (individual or brand)

video_views_for_the_last_30_days: Total video views in the last 30 days

lowest_monthly_earnings: Lowest estimated monthly earnings from the channel

highest_monthly_earnings: Highest estimated monthly earnings from the channel

lowest_yearly_earnings: Lowest estimated yearly earnings from the channel

highest_yearly_earnings: Highest estimated yearly earnings from the channel

subscribers_for_last_30_days: Number of new subscribers gained in the last 30 days

created_year: Year when the YouTube channel was created

created_month: Month when the YouTube channel was created

created_date: Exact date of the YouTube channel’s creation

Gross tertiary education enrollment (%): Percentage of the population enrolled in tertiary 
education in the country

Population: Total population of the country

Unemployment rate: Unemployment rate in the country

Urban_population: Percentage of the population living in urban areas

Latitude: Latitude coordinate of the country’s location

Longitude: Longitude coordinate of the country’s location

## EDA:

Был проведен разведовательный анализ данных. Была просмотрена основная информация. 

Были проверены выбросы с помощью Box-plot. Как выбросы в основном были помечены признаки у каналов имеющих высокие, относительно других, показатели по данным признакам. 

### Визуально проверил: 

Как категории влияют на количество просмотров; 

Влияет ли количество видео в категории на общее число просмотров категории; 

Какие категории преобладают для каналов разных стран;  

Каналы из каких стран преобладают в датасете;

Как зависят показатели дохода от числа новых подписчиков за 30 дней;

Как год создания влияет на общее число подписчиков;

### Изобразил матрицу корреляции

<img width="776" height="650" alt="image" src="https://github.com/user-attachments/assets/778b1bf0-a17a-4b40-aa09-0bc7283f5e12" />

### Заполнил пропуски

Признаки относящиеся к странам, где проживает автор канала, заполнил группировкой по странам, также заполнил пропуски признака аббревиатуры страны.

Пропуски в других признаках решено было оставить без изменений, ввиду невозможности их заполнения достовернными данными.

## Корреляционный анализ:

### Для столбцов "subscribers" и"video views" были:

Отфильтрованы данные - были убраны строки, где кол-во просмотров равны нулю;

Рассчитан коэффициент корреляции Пирсона (результат - 0.82);

Построена модель линейной регрессии и расчитана точность на тестовой выборке;

Расчитанная точность = 0.66, ниже приведен график остатков

<img width="765" height="434" alt="image" src="https://github.com/user-attachments/assets/b37556c5-a98b-404d-bc9e-bf268dd42c2f" />

Также был проделан аналогичный эксперимент, но с оставлением нулевых строк. 

Расчитанная точность = 0.34, ниже приведен график остатков

<img width="766" height="421" alt="image" src="https://github.com/user-attachments/assets/0f007224-98d2-4c39-a2c0-9122a6305738" />

## Классификация:

### Для решения задачи классификации были:

Определены две самые популярные категории каналов;

В качестве признаков использованы столбцы ‘video views’, ‘subscribers’, ‘uploads’, были убраны строки с кол-вом просмотров равным нулю;

В качестве целевой переменной использовался признак 'category';

Разделена выборка на тестовую и тренировочную;

Построена модель логистической регрессии;

Исправлен дисбаланс классов с помощью RandomOverSampler;

<img width="769" height="433" alt="image" src="https://github.com/user-attachments/assets/1aec4dea-cf43-49e0-872c-b11c15b8f9ef" />

Далее модель была оценена с помощью метода score и кросс-валидации. Метод score дал результат - 0.67, кросс-валидация - 0.68.
