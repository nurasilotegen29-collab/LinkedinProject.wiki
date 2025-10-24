import java.util.*;
// 1. COMMAND PATTERN

interface ICommand {
    void execute();
    void undo();
}

class Light {
    public void on() { System.out.println("Свет включен."); }
    public void off() { System.out.println("Свет выключен."); }
}

class Television {
    public void on() { System.out.println("Телевизор включен."); }
    public void off() { System.out.println("Телевизор выключен."); }
}

class AirConditioner {
    private int temperature = 24;
    public void on() { System.out.println("Кондиционер включен (температура " + temperature + "°C)."); }
    public void off() { System.out.println("Кондиционер выключен."); }
    public void setTemperature(int t) {
        System.out.println("Температура установлена на " + t + "°C.");
        temperature = t;
    }
}
class LightOnCommand implements ICommand {
    private Light light;
    public LightOnCommand(Light light) { this.light = light; }
    public void execute() { light.on(); }
    public void undo() { light.off(); }
}

class LightOffCommand implements ICommand {
    private Light light;
    public LightOffCommand(Light light) { this.light = light; }
    public void execute() { light.off(); }
    public void undo() { light.on(); }
}

class TelevisionOnCommand implements ICommand {
    private Television tv;
    public TelevisionOnCommand(Television tv) { this.tv = tv; }
    public void execute() { tv.on(); }
    public void undo() { tv.off(); }
}

class TelevisionOffCommand implements ICommand {
    private Television tv;
    public TelevisionOffCommand(Television tv) { this.tv = tv; }
    public void execute() { tv.off(); }
    public void undo() { tv.on(); }
}

class ACOnCommand implements ICommand {
    private AirConditioner ac;
    public ACOnCommand(AirConditioner ac) { this.ac = ac; }
    public void execute() { ac.on(); }
    public void undo() { ac.off(); }
}

class ACSetTempCommand implements ICommand {
    private AirConditioner ac;
    private int prevTemp;
    private int newTemp;
    public ACSetTempCommand(AirConditioner ac, int temp) { this.ac = ac; this.newTemp = temp; }
    public void execute() {
        prevTemp = newTemp - 3;
        ac.setTemperature(newTemp);
    }
    public void undo() { ac.setTemperature(prevTemp); }
}
class MacroCommand implements ICommand {
    private List<ICommand> commands = new ArrayList<>();
    public void addCommand(ICommand cmd) { commands.add(cmd); }
    public void execute() { for (ICommand cmd : commands) cmd.execute(); }
    public void undo() { for (int i = commands.size() - 1; i >= 0; i--) commands.get(i).undo(); }
}
class RemoteControl {
    private ICommand onCommand;
    private ICommand offCommand;
    private Stack<ICommand> history = new Stack<>();

    public void setCommands(ICommand onCommand, ICommand offCommand) {
        this.onCommand = onCommand;
        this.offCommand = offCommand;
    }

    public void pressOnButton() {
        if (onCommand != null) { onCommand.execute(); history.push(onCommand); }
        else System.out.println("Ошибка: кнопка не назначена!");
    }

    public void pressOffButton() {
        if (offCommand != null) { offCommand.execute(); history.push(offCommand); }
        else System.out.println("Ошибка: кнопка не назначена!");
    }

    public void pressUndoButton() {
        if (!history.isEmpty()) {
            ICommand cmd = history.pop();
            System.out.print("Отмена: ");
            cmd.undo();
        } else System.out.println("Нет команд для отмены.");
    }
}
// 2. TEMPLATE METHOD

abstract class Beverage {
    public final void prepareRecipe() {
        boilWater();
        brew();
        pourInCup();
        addCondiments();
    }

    private void boilWater() { System.out.println("Кипячение воды..."); }
    private void pourInCup() { System.out.println("Наливание в чашку..."); }

    protected abstract void brew();
    protected abstract void addCondiments();
}

class Tea extends Beverage {
    protected void brew() { System.out.println("Заваривание чая..."); }
    protected void addCondiments() { System.out.println("Добавление лимона..."); }
}

class Coffee extends Beverage {
    protected void brew() { System.out.println("Заваривание кофе..."); }
    protected void addCondiments() { System.out.println("Добавление сахара и молока..."); }
}

class HotChocolate extends Beverage {
    protected void brew() { System.out.println("Растворение шоколада..."); }
    protected void addCondiments() { System.out.println("Добавление сливок..."); }
}
// 3. MEDIATOR PATTERN

interface IMediator {
    void sendMessage(String message, Colleague sender);
    void registerColleague(Colleague c);
}

abstract class Colleague {
    protected IMediator mediator;
    protected String name;
    public Colleague(IMediator mediator, String name) {
        this.mediator = mediator;
        this.name = name;
    }
    public abstract void receiveMessage(String message);
    public void send(String message) {
        System.out.println(name + " отправляет сообщение: " + message);
        mediator.sendMessage(message, this);
    }
}

class ChatMediator implements IMediator {
    private List<Colleague> colleagues = new ArrayList<>();
    public void registerColleague(Colleague c) { colleagues.add(c); }
    public void sendMessage(String message, Colleague sender) {
        for (Colleague c : colleagues) {
            if (c != sender) c.receiveMessage(message);
        }
    }
}

class User extends Colleague {
    public User(IMediator mediator, String name) { super(mediator, name); }
    public void receiveMessage(String message) {
        System.out.println(name + " получил сообщение: " + message);
    }
}

 class CombinedPatternsApp {
    public static void main(String[] args) {
        System.out.println(">> COMMAND PATTERN: Умный дом\n");
        Light light = new Light();
        Television tv = new Television();
        AirConditioner ac = new AirConditioner();

        RemoteControl remote = new RemoteControl();
        ICommand lightOn = new LightOnCommand(light);
        ICommand lightOff = new LightOffCommand(light);
        ICommand tvOn = new TelevisionOnCommand(tv);
        ICommand tvOff = new TelevisionOffCommand(tv);
        ICommand acOn = new ACOnCommand(ac);
        ICommand acTemp = new ACSetTempCommand(ac, 21);

        remote.setCommands(lightOn, lightOff);
        remote.pressOnButton();
        remote.pressOffButton();
        remote.pressUndoButton();

        remote.setCommands(tvOn, tvOff);
        remote.pressOnButton();
        remote.pressOffButton();

        remote.setCommands(acOn, acTemp);
        remote.pressOnButton();
        remote.pressOffButton();

        System.out.println("\n>> TEMPLATE METHOD PATTERN: Приготовление напитков\n");
        Beverage tea = new Tea();
        Beverage coffee = new Coffee();
        Beverage chocolate = new HotChocolate();

        System.out.println("Приготовление чая:");
        tea.prepareRecipe();
        System.out.println("\nПриготовление кофе:");
        coffee.prepareRecipe();
        System.out.println("\nПриготовление горячего шоколада:");
        chocolate.prepareRecipe();

        System.out.println("\n>> MEDIATOR PATTERN: Чат-система\n");
        ChatMediator chat = new ChatMediator();
        User alice = new User(chat, "Алиса");
        User bob = new User(chat, "Боб");
        User charlie = new User(chat, "Чарли");

        chat.registerColleague(alice);
        chat.registerColleague(bob);
        chat.registerColleague(charlie);

        alice.send("Привет всем!");
        bob.send("Привет, Алиса!");
        charlie.send("Всем привет!");
    }
}
