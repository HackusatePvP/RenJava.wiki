Persistent data is data that is saved into the save file. This data can be located inside any class as long as the class implements PersistentData and the class is registered.
```java
public class MyDataClass implements PersistentData {
    
}
```
PersistentData only works on fields and the field must be annotated with @Data
```java
public class MyDataClass implements PersistentData {
    @Data
    private int money = 1000000; //I'm rich! Lets save this
}
```
There are limitations on what data you can save and what fields are allowed. First the fields cannot be final as they have to be modified when loading. Only generic types are allowed such as; String, Boolean, Integer, Double, Float, Long, Byte. You can use getter and setter methods for the fields.
PersistentData only works on fields and the field must be annotated with @Data
```java
public class MyDataClass implements PersistentData {
    @Data
    private int money = 1000000; //I'm rich! Lets save this

    public int getMoney() {
        return money;
    }

    public void setMoney(int amount) {
        money = amount;
    }
}
```

## Registering data
All data classes must be registered before the story starts. You can register your data in any of the RenJava loading functions. In this example I will use `createBaseData();`

```java
@Override
public void createBaseData() {
    MyDataClass dataClass = new MyDataClass();
    this.registerData(dataClass); // registerData function is inherited by RenJava. This is why there is no previous references to it.
}
```

## Practical Examples
**WARNING** This section is outdated. Characters are already registered as data classes, however the example below still explains the concept (as long as its not a character class.)
In most cases you probably want to store data inside your character classes. Let's say for this example I want to store a characters money level and xp for my adventure visual novel.
```java MyRenJavaClass
@Override
public void createBaseData() {
   MyMainCharacter mc = new MyMainCharacter("mc", "To set by User Input", Color.WHITE); // This is a class which extends MainCharacter
   this.registerData(mc);
}
```

```java
public class MyMainCharacter extends MainCharacter implements PersistentData {
    @Data private int money;
    @Data private int level;
    @Data private int xp;

    public MyMainCharacter(String id, String name, Color color) {
        super(id, name, color);
        // Default 100 money and level 1
        this.money = 100;
        this.level = 1;
    }

    public int getMoney() {
        return money;
    }
    public void setMoney(int amount) {
        this.money = amount;
    }
    public int getLevel() {
        return level;
    }
    public void setLevel(int amount) {
        this.level = amount;
    }
    public int getXp() {
        return xp;
    }
    public void setXp(int amount) {
        this.xp = amount;
    }
}
```
When we create our character we can register it using `RenJava#registerData(PersistentData data)`

## Save Files
Save files are rather simple and they are easy to edit. Keep in mind there is currently no encryption done to stop users from editing save files and there most likely won't be added encryption later on either. Save files work simiilar to YAML for its format.
```yaml
this.is.a.class.where.PersistentData.is.located.MyClass:
    field1: field1Value
    field2: field2Value
    field3: field3Value
```