# Screen locker
Предназначен для скрытия/блокировки сцены на момент загрузки/ожидания.

## Детали реализации
Реализация наследуется от базового класса `ScreenLockerManagerBase`. Создается префаб, который либо размещается в корне сцены, либо инжектится следующим образом:
```c#
public override void InstallBindings()
{
	Container.Bind<IScreenLockerManager>().FromComponentInNewPrefabResource(@"ScreenLocker").AsSingle();
}
```

Все экраны-блокировщики должны быть унаследованы от `ScreenLocker<T>` и добавлены в список блокировщиков Менеджера.
```c#
public abstract class CommonScreenLockerBase : ScreenLocker<CommonScreenLockerBase>
{
...
}
```

Для корректной работы менеджера для всех экранов-блокировщиков должно быть определено поле `LockerType`, возвращающее тип блокировки, за который отвечает данный блокировщик. Список блокировщиков не должен содержать более одного экрана-блокировщика для одного и того же типа блокировки.
