
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

interface ICommand {
    void execute();
    void undo();
}

class Light {
    private final String name;
    private boolean on = false;
    public Light(String name) { this.name = name; }
    public void on() { on = true; System.out.println("Light '" + name + "' is ON"); }
    public void off() { on = false; System.out.println("Light '" + name + "' is OFF"); }
    public boolean isOn() { return on; }
}

class Door {
    private final String name;
    private boolean open = false;
    public Door(String name) { this.name = name; }
    public void open() { open = true; System.out.println("Door '" + name + "' is OPEN"); }
    public void close() { open = false; System.out.println("Door '" + name + "' is CLOSED"); }
    public boolean isOpen() { return open; }
}

class Thermostat {
    private final String name;
    private int temperature;
    public Thermostat(String name, int initial) { this.name = name; this.temperature = initial; }
    public void increase(int delta) { temperature += delta; System.out.println("Thermostat '" + name + "' temp increased to " + temperature + "°C"); }
    public void decrease(int delta) { temperature -= delta; System.out.println("Thermostat '" + name + "' temp decreased to " + temperature + "°C"); }
    public int getTemperature() { return temperature; }
}

class LightOnCommand implements ICommand {
    private final Light light;
    public LightOnCommand(Light light) { this.light = light; }
    public void execute() { light.on(); }
    public void undo() { light.off(); }
}
class LightOffCommand implements ICommand {
    private final Light light;
    public LightOffCommand(Light light) { this.light = light; }
    public void execute() { light.off(); }
    public void undo() { light.on(); }
}

class DoorOpenCommand implements ICommand {
    private final Door door;
    public DoorOpenCommand(Door door) { this.door = door; }
    public void execute() { door.open(); }
    public void undo() { door.close(); }
}
class DoorCloseCommand implements ICommand {
    private final Door door;
    public DoorCloseCommand(Door door) { this.door = door; }
    public void execute() { door.close(); }
    public void undo() { door.open(); }
}

class ThermostatIncreaseCommand implements ICommand {
    private final Thermostat t;
    private final int delta;
    public ThermostatIncreaseCommand(Thermostat t, int delta) { this.t = t; this.delta = delta; }
    public void execute() { t.increase(delta); }
    public void undo() { t.decrease(delta); }
}
class ThermostatDecreaseCommand implements ICommand {
    private final Thermostat t;
    private final int delta;
    public ThermostatDecreaseCommand(Thermostat t, int delta) { this.t = t; this.delta = delta; }
    public void execute() { t.decrease(delta); }
    public void undo() { t.increase(delta); }
}

class MacroCommand implements ICommand {
    private final List<ICommand> commands;
    public MacroCommand(List<ICommand> commands) { this.commands = (commands == null) ? new ArrayList<>() : new ArrayList<>(commands); }
    public void execute() { for (ICommand c : commands) c.execute(); }
    public void undo() { for (int i = commands.size()-1; i >= 0; i--) commands.get(i).undo(); }
}

class Invoker {
    private final Map<Integer, ICommand> slots = new HashMap<>();
    private final Deque<ICommand> history = new ArrayDeque<>();
    private final int historyLimit;
    public Invoker(int historyLimit) { this.historyLimit = Math.max(1, historyLimit); }

    public void setCommand(int slot, ICommand cmd) { slots.put(slot, cmd); }

    public void press(int slot) {
        ICommand cmd = slots.get(slot);
        if (cmd == null) {
            System.out.println("[Invoker] No command assigned to slot " + slot);
            return;
        }
        try {
            cmd.execute();
            pushHistory(cmd);
        } catch (Exception ex) {
            System.out.println("[Invoker] Error executing command: " + ex.getMessage());
        }
    }

    public void pressUndo() {
        if (history.isEmpty()) {
            System.out.println("[Invoker] Nothing to undo.");
            return;
        }
        ICommand cmd = history.pop();
        try {
            cmd.undo();
        } catch (Exception ex) {
            System.out.println("[Invoker] Error undoing command: " + ex.getMessage());
        }
    }

    private void pushHistory(ICommand cmd) {
        history.push(cmd);
        while (history.size() > historyLimit) history.removeLast();
    }
}

abstract class Beverage {
    public final void prepareRecipe() {
        boilWater();
        brew();
        pourInCup();
        if (customerWantsCondiments()) {
            addCondiments();
        } else {
            System.out.println("Skipping condiments.");
        }
    }

    private void boilWater() { System.out.println("Boiling water..."); }
    protected abstract void brew();
    private void pourInCup() { System.out.println("Pouring into cup..."); }
    protected abstract void addCondiments();
    protected boolean customerWantsCondiments() {
        try {
            if (System.console() == null) {
                Scanner s = new Scanner(System.in);
                System.out.print("Add condiments? (y/n) [default y]: ");
                if (s.hasNextLine()) {
                    String line = s.nextLine().trim().toLowerCase();
                    if (line.equals("n") || line.equals("no")) return false;
                    return true;
                } else {
                    return true;
                }
            } else {
                String line = System.console().readLine("Add condiments? (y/n) [default y]: ");
                if (line == null) return true;
                line = line.trim().toLowerCase();
                return !(line.equals("n") || line.equals("no"));
            }
        } catch (Exception ex) {
            return true;
        }
    }
}

class Tea extends Beverage {
    protected void brew() { System.out.println("Steeping the tea..."); }
    protected void addCondiments() { System.out.println("Adding lemon..."); }
}

class Coffee extends Beverage {
    protected void brew() { System.out.println("Brewing the coffee..."); }
    protected void addCondiments() { System.out.println("Adding sugar and milk..."); }
}

interface IMediator {
    void register(User user);
    void unregister(User user);
    void sendBroadcast(String channel, User from, String message);
    void sendPrivate(User from, User to, String message);
    void joinChannel(String channel, User user);
    void leaveChannel(String channel, User user);
}

class ChatRoomMediator implements IMediator {
    private final Map<String, Set<User>> channels = new ConcurrentHashMap<>();

    public void register(User user) {
        user.setMediator(this);
        System.out.println("[Chat] Registered user '" + user.getName() + "'");
    }

    public void unregister(User user) {
        for (String ch : channels.keySet()) {
            channels.get(ch).remove(user);
        }
        System.out.println("[Chat] Unregistered user '" + user.getName() + "'");
    }

    public void joinChannel(String channel, User user) {
        channels.computeIfAbsent(channel, k -> Collections.synchronizedSet(new HashSet<>())).add(user);
        broadcastSystem(channel, user.getName() + " joined channel " + channel);
    }

    public void leaveChannel(String channel, User user) {
        Set<User> set = channels.get(channel);
        if (set != null && set.remove(user)) {
            broadcastSystem(channel, user.getName() + " left channel " + channel);
        }
    }

    public void sendBroadcast(String channel, User from, String message) {
        Set<User> set = channels.get(channel);
        if (set == null) {
            System.out.println("[Chat] Channel '" + channel + "' does not exist.");
            return;
        }
        if (!set.contains(from)) {
            System.out.println("[Chat] User '" + from.getName() + "' is not in channel '" + channel + "'. Message not sent.");
            return;
        }
        for (User u : set) {
            if (!u.equals(from)) u.receive(channel, from, message);
        }
    }

    public void sendPrivate(User from, User to, String message) {
        if (to == null) {
            System.out.println("[Chat] Private message failed: recipient is null.");
            return;
        }
        to.receivePrivate(from, message);
    }

    private void broadcastSystem(String channel, String text) {
        Set<User> set = channels.get(channel);
        if (set == null) return;
        for (User u : set) u.receiveSystem(channel, text);
    }
}

class User {
    private final String name;
    private IMediator mediator;

    public User(String name) { this.name = name; }

    public String getName() { return name; }

    public void setMediator(IMediator m) { this.mediator = m; }

    public void join(String channel) {
        if (mediator == null) { System.out.println("[User] Mediator not set for user " + name); return; }
        mediator.joinChannel(channel, this);
    }

    public void leave(String channel) {
        if (mediator == null) { System.out.println("[User] Mediator not set for user " + name); return; }
        mediator.leaveChannel(channel, this);
    }

    public void sendToChannel(String channel, String message) {
        if (mediator == null) { System.out.println("[User] Mediator not set for user " + name); return; }
        mediator.sendBroadcast(channel, this, message);
    }

    public void sendPrivate(User to, String message) {
        if (mediator == null) { System.out.println("[User] Mediator not set for user " + name); return; }
        mediator.sendPrivate(this, to, message);
    }

    public void receive(String channel, User from, String message) {
        System.out.println("[" + channel + "] " + from.getName() + " -> " + name + ": " + message);
    }

    public void receivePrivate(User from, String message) {
        System.out.println("[Private] " + from.getName() + " -> " + name + ": " + message);
    }

    public void receiveSystem(String channel, String message) {
        System.out.println("[System][" + channel + "] " + message);
    }
}

 class CombinedPatternsApp {
    public static void main(String[] args) {
        System.out.println("=== Combined Patterns Demo ===\n");

        System.out.println(">> COMMAND PATTERN: Smart Home Demo");
        Light livingLight = new Light("Living Room");
        Door frontDoor = new Door("Front Door");
        Thermostat thermostat = new Thermostat("Home Thermostat", 22);

        Invoker invoker = new Invoker(10); // history up to 10 commands

        invoker.setCommand(1, new LightOnCommand(livingLight));
        invoker.setCommand(2, new LightOffCommand(livingLight));
        invoker.setCommand(3, new DoorOpenCommand(frontDoor));
        invoker.setCommand(4, new DoorCloseCommand(frontDoor));
        invoker.setCommand(5, new ThermostatIncreaseCommand(thermostat, 2));
        invoker.setCommand(6, new ThermostatDecreaseCommand(thermostat, 2));

        invoker.press(1); // light on
        invoker.press(3); // door open
        invoker.press(5); // temp +2
        invoker.pressUndo();
        invoker.pressUndo();

        List<ICommand> leaveCommands = Arrays.asList(
                new LightOffCommand(livingLight),
                new DoorCloseCommand(frontDoor),
                new ThermostatDecreaseCommand(thermostat, 3)
        );
        invoker.setCommand(9, new MacroCommand(leaveCommands));
        System.out.println("[Invoker] Executing macro (leave home):");
        invoker.press(9);
        invoker.pressUndo(); // undo macro

        System.out.println("\n");

        System.out.println(">> TEMPLATE METHOD: Beverage Demo");
        Beverage tea = new Tea();
        Beverage coffee = new Coffee();

        System.out.println("\nPreparing Tea:");
        tea.prepareRecipe();

        System.out.println("\nPreparing Coffee:");
        coffee.prepareRecipe();

        System.out.println("\n");

        System.out.println(">> MEDIATOR PATTERN: Chat Demo");
        ChatRoomMediator chat = new ChatRoomMediator();
        User alice = new User("Alice");
        User bob = new User("Bob");
        User carol = new User("Carol");

        chat.register(alice);
        chat.register(bob);
        chat.register(carol);

        alice.join("general");
        bob.join("general");
        carol.join("news");

        alice.sendToChannel("general", "Hi everyone!");
        bob.sendToChannel("general", "Hello Alice!");
        carol.sendToChannel("general", "Am I in general?"); // not a member -> won't send

        alice.sendPrivate(bob, "Let's meet at 5pm.");

        carol.join("general");
        carol.sendToChannel("general", "Now I'm here!");

        chat.unregister(bob);
        alice.sendToChannel("general", "Bob left?");

        System.out.println("\nDemo complete.");
    }
}
