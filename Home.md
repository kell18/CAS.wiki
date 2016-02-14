###CAS. Content analysis system

####Метрики актуальности контента
1. ViralityMetric - репосты
2. LikingMetric - лайки
3. RelevanceMetric - релевантность (к объекту напрямую или по цепочке ссылок)
4. GeolocationMetric - местоположение (но только если смогли выделить локацию объекта, если нет - все равны)
5. CompetenceMetric - компетенции (можно определять по образованию/деятельности/месту работы автора субъекта)
6. WorldviewMetric - мировоззрение (пример: чем больше в коментариях либералов, тем меньше оценка актуальности их комментариев с точки зрения этой метрики)


####Модель
* SubjectActuality(object, subject) = SUM(Metric_i(object, subject) * Weight_i)

где Weight_i - весовой коэффициент метрики, причём:
	1 < Weight_i < 10 // TODO

* SubjectVersatility(subject, siblings) = WorldviewMetric(subject) / (SUM(WorldviewMetric(siblings) == WorldviewMetric(subject)) + WorldviewMetric(subject)) * Weight
