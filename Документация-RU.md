# Функции

Расчёт дискриминанта
> Discr (a, b, c)

Нахождение стороны C по теореме пифагора
> findСAtteorPifag (a, b)

Нахождение стороны A по теореме пифагора
> findСAtteorPifag (a, b)

Нахождение стороны B по теореме пифагора
> findСAtteorPifag (a, b)

Нахождение стороны по теореме косинусов
> TeorCOS (b, c, alpha)

Нахождение стороны A по теореме синусов
> TeorSINfindA (b, alpha, beta)

Нахождение стороны B по теореме синусов
> TeorSINfindB (a, alpha, beta)

Нахождение sinα по теореме синусов
> TeorSINfindSINalpha (a, b, beta)

Нахождение sinβ по теореме синусов
> TeorSINfindSINbeta (a, b, alpha)

Нахождение площади треугольника по двум сторонам и углу между ними
> StreAtStor (a, b, gamma)

Нахождение площади треугольника по теореме Герона
> StreAtGeron (a, b, c)

Нахождение площади треугольника по радиусу описанной окружности
> StreAtRadius (a, b, c, R)

Нахождение радиуса описанной окружности
> RadiusOUT (a, n)

Нахождение радиуса вписанной окружности
> RadiusIN (a, n)

Нахождение длины окружности при π= 3,14
> DlinOkrMin (R)

Нахождение длины окружности при π= 3,141592653589793238462643383279
> DlinOkrMax (R)

Нахождение длины дуги при π= 3,14
> DlinDugMin (R, n)

Нахождение длины дуги при π= 3,141592653589793238462643383279
> DlinDugMax (R, n)

Нахождение площади круга при π= 3,14
> SCrugMin (R, n)

Нахождение длины дуги при π= 3,141592653589793238462643383279
> SCrugMax (R, n)

Нахождение площади сектора при π= 3,14
> SSectorMin (R, n)

Нахождение площади сектора при π= 3,141592653589793238462643383279
> SSectorMax (R, n)

Сила всемирного тяготения
> PhysFInWorld (m1, m2, R)

Сила свободного падения
> PhysFreeFall (m1, m2, R)

Нахождение Кинитической энергии
> PhysEkin (m, V)

Нахождение потенциальной энергии
> PhysEpot (m, h)

Нахождение Силы которая действует на плечо l1
> PhysStickLengthFindF1 (l1, F2, l2)

Нахождение Силы которая действует на плечо l2
> PhysStickLengthFindF2 (F1, l1,  l2)

Нахождение длинны плеча l1
> PhysStickLengthFindl1 (F1, F2, l2)

Нахождение длинны плеча l2
> PhysStickLengthFindl2 (F1, l1, F2)

Нахождение коэффициента полезного действия
> PhysKPD (Ap, Az)

Нахождение давления на сосуд
> PhysLawPaskal (Ap, Az, type)

type:
water
	  ro = 1000;
	
benzin
	  ro = 710;


spirt
	  ro = 800;

kerosin
	  ro = 800;


caroil
		ro = 900;


milkcell
 	  ro = 1030;


watermors
		ro = 1030;


rtut
		ro = 13600;


woodsosn
		ro = 400;


parafin
		ro = 900;


alum
		ro = 2700;


mramor
		ro = 2700;


zink
		ro = 7100;


stail
		ro = 7800;


cuprum
		ro = 8900;


svin
		ro = 11350;


Нахождение выталкивающей силы
> PhysLawArhimeda (Vpog, type)

type:
water
	  ro = 1000;
	
benzin
	  ro = 710;


spirt
	  ro = 800;

kerosin
	  ro = 800;


caroil
		ro = 900;


milkcell
 	  ro = 1030;


watermors
		ro = 1030;


rtut
		ro = 13600;


woodsosn
		ro = 400;


parafin
		ro = 900;


alum
		ro = 2700;


mramor
		ro = 2700;


zink
		ro = 7100;


stail
		ro = 7800;


cuprum
		ro = 8900;


svin
		ro = 11350;
		
Нахождение факториала числа
> faktorial (n)

# Векторы
Нахождение суммы векторов в 2D пространстве
> VectSumm2D (ax, bx, ay, by)

Нахождение суммы векторов в 3D пространстве
> VectSumm3D (ax, bx, ay, by, az, bz)

Нахождение разности векторов в 2D пространстве
> VectDiffer2D (ax, bx, ay, by)

Нахождение разности векторов в 3D пространстве
> VectDiffer3D (ax, bx, ay, by, az, bz)

Умножение вектора на число (скаляр) в 2D пространстве
> VectMultiplScal2D (ax, ay, count)

Умножение вектора на число (скаляр) в 2D пространстве
> VectMultiplScal3D (ax, ay, az, count)

Нахождение длинны вектора в 2D пространстве
> VectLength2D (ax, ay, count)

Нахождение длинны вектора в 2D пространстве
> VectLength3D (ax, ay, az, count)

Умножение векторов в 2D пространстве
VectMultipl2D (ax, bx, ay, by)

Умножение векторов в 3D пространстве
VectMultipl3D (ax, bx, ay, by, cx, cy)