## Model

```csharp
public class AnimalSettings
{
    [Option("-a|--alive [VALUE]")]
    [Description("Indicates whether or not the animal is alive.")]
    public bool IsAlive { get; set; }
}

public class MammalSettings : AnimalSettings
{
    [Option("--name <VALUE>")]
    public string Name { get; set; }
}

public class DogSettings : MammalSettings
{
    [Option("-g|--good-boy [VALUE]")]
    public bool GoodBoy { get; set; }

    [Argument(0, "[AGE]")]
    public int Age { get; set; }
}

public class DogCommand : Command<DogSettings>
{
}

public class HorseCommand : Command<MammalSettings>
{
}
```

## Test case #1

```csharp
config.AddCommand<AnimalSettings>("animal", animal =>
{
    animal.AddCommand<MammalSettings>("mammal", mammal =>
    {
        mammal.AddCommand<DogCommand>("dog");
        mammal.AddCommand<HorseCommand>("horse");
    });
});
```

```
./program.exe animal --alive mammal --name Rufus dog 12 --good-boy

Age=12
GoodBoy=true
Name=Rufus
IsAlive=true
```

## Test case #2

```csharp
config.AddCommand<DogCommand>("dog");
```

```
./program.exe dog 12 --good-boy --name Rufus --alive

Age=12
GoodBoy=true
Name=Rufus
IsAlive=true
```

## Test case #3

```csharp
config.AddCommand<AnimalSettings>("animal", animal =>
{
    animal.AddCommand<DogCommand>("dog");
    animal.AddCommand<HorseCommand>("horse");
});
```

```
./program.exe animal dog 12 --good-boy --name Rufus

Age=12
GoodBoy=true
Name=Rufus
IsAlive=false
```