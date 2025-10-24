import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
class PatternsModule07 {
    interface ICommand {
        void execute();
        void undo();
    }
    // Receiver classes
    static class Light {
        private final String location;
        private boolean on = false;
        public Light(String location) { this.location = location; }
        public void on() { on = true; System.out.println("Light in " + location + " is ON"); }
        public void off() { on = false; System.out.println("Light in " + location + " is OFF"); }
        public boolean isOn() { return on; }
    }
    static class AirConditioner {
        private final String location;
        private int temperature = 24;
        private boolean on = false;
        public AirConditioner(String location) { this.location = location; }
        public void on() { on = true; System.out.println("AC in " + location + " is ON (temp=" + temperature + "°C)"); }
        public void off() { on = false; System.out.println("AC in " + location + " is OFF"); }
        public void setTemperature(int t) { temperature = t; System.out.println("AC in " + location + " temperature set to " + temperature + "°C"); }
        public int getTemperature() { return temperature; }
        public boolean isOn() { return on; }
    }
    static class Television {
        private final String location;
        private boolean on = false;
        private int channel = 1;
        public Television(String location) { this.location = location; }
        public void on() { on = true; System.out.println("TV in " + location + " is ON (channel " + channel + ")"); }
        public void off() { on = false; System.out.println("TV in " + location + " is OFF"); }
        public void setChannel(int ch) { channel = ch; System.out.println("TV in " + location + " set to channel " + channel); }
        public boolean isOn() { return on; }
    }
    static class LightOnCommand implements ICommand {
        private final Light light;
        public LightOnCommand(Light light) { this.light = light; }
        @Override public void execute() { light.on(); }
        @Override public void undo() { light.off(); }
    }
    static class LightOffCommand implements ICommand {
        private final Light light;
        public LightOffCommand(Light light) { this.light = light; }
        @Override public void execute() { light.off(); }
        @Override public void undo() { light.on(); }
    }
    static class ACOnCommand implements ICommand {
        private final AirConditioner ac;
        public ACOnCommand(AirConditioner ac) { this.ac = ac; }
        @Override public void execute() { ac.on(); }
        @Override public void undo() { ac.off(); }
    }
    static class ACOffCommand implements ICommand {
        private final AirConditioner ac;
        public ACOffCommand(AirConditioner ac) { this.ac = ac; }
        @Override public void execute() { ac.off(); }
        @Override public void undo() { ac.on(); }
    }
    static class ACSetTempCommand implements ICommand {
        private final AirConditioner ac;
        private final int newTemp;
        private int prevTemp;
        public ACSetTempCommand(AirConditioner ac, int newTemp) { this.ac = ac; this.newTemp = newTemp; }
        @Override public void execute() { prevTemp = ac.getTemperature(); ac.setTemperature(newTemp); }
        @Override public void undo() { ac.setTemperature(prevTemp); }
    }
    static class TVOnCommand implements ICommand {
        private final Television tv;
        public TVOnCommand(Television tv) { this.tv = tv; }
        @Override public void execute() { tv.on(); }
        @Override public void undo() { tv.off(); }
    }
    static class TVOffCommand implements ICommand {
        private final Television tv;
        public TVOffCommand(Television tv) { this.tv = tv; }
        @Override public void execute() { tv.off(); }
        @Override public void undo() { tv.on(); }
    }
    static class TVSetChannelCommand implements ICommand {
        private final Television tv;
        private final int channel;
        private int prevChannel;
        public TVSetChannelCommand(Television tv, int channel) { this.tv = tv; this.channel = channel; }
        @Override public void execute() {  prevChannel = 1; tv.setChannel(channel); }
        @Override public void undo() { tv.setChannel(prevChannel); }
    }
    static class MacroCommand implements ICommand {
        private final List<ICommand> commands = new ArrayList<>();
        public MacroCommand(List<ICommand> cmds) { if (cmds != null) commands.addAll(cmds); }
        @Override public void execute() { for (ICommand c : commands) c.execute(); }
        @Override public void undo() { ListIterator<ICommand> it = commands.listIterator(commands.size()); while (it.hasPrevious()) it.previous().undo(); }
    }
    static class RemoteControl {
        private final Map<Integer, ICommand> slots = new HashMap<>();
        private final Deque<ICommand> history = new ArrayDeque<>();
        private final Deque<ICommand> redoStack = new ArrayDeque<>();
        public void setCommand(int slot, ICommand command) { slots.put(slot, command); }
        public void press(int slot) {
            ICommand cmd = slots.get(slot);
            if (cmd == null) {
                System.out.println("[Remote] No command assigned to slot " + slot);
                return;
            }
            cmd.execute();
            history.push(cmd);
            redoStack.clear();
        }

        public void pressUndo() {
            if (history.isEmpty()) {
                System.out.println("[Remote] Nothing to undo.");
                return;
            }
            ICommand cmd = history.pop();
            cmd.undo();
            redoStack.push(cmd);
        }

        public void pressRedo() {
            if (redoStack.isEmpty()) {
                System.out.println("[Remote] Nothing to redo.");
                return;
            }
            ICommand cmd = redoStack.pop();
            cmd.execute();
            history.push(cmd);
        }
        public void setMacro(int slot, List<ICommand> commands) {
            MacroCommand macro = new MacroCommand(commands);
            setCommand(slot, macro);
            System.out.println("[Remote] Macro assigned to slot " + slot);
        }
    }
    static abstract class ReportGenerator {
        public final void generateReport() {
            fetchData();
            formatHeader();
            formatBody();
            formatFooter();
            if (customerWantsSave()) saveReport();
            logGeneration();
        }

        protected abstract void fetchData();
        protected void formatHeader() { System.out.println("[Report] Default header"); }
        protected abstract void formatBody();
        protected void formatFooter() { System.out.println("[Report] Default footer"); }
        protected boolean customerWantsSave() { return true; } // hook
        protected void saveReport() { System.out.println("[Report] Saving report to disk (mock)"); }
        protected void logGeneration() { System.out.println("[Report] Generation complete at " + new Date()); }
    }

    static class PdfReport extends ReportGenerator {
        @Override protected void fetchData() { System.out.println("[PDF] Fetching data for PDF"); }
        @Override protected void formatBody() { System.out.println("[PDF] Formatting body with PDF styles"); }
        @Override protected void formatHeader() { System.out.println("[PDF] PDF header with logo"); }
        @Override protected void saveReport() { System.out.println("[PDF] Save as .pdf (mock)"); }
    }

    static class ExcelReport extends ReportGenerator {
        @Override protected void fetchData() { System.out.println("[Excel] Fetching spreadsheet data"); }
        @Override protected void formatBody() { System.out.println("[Excel] Formatting rows and columns"); }
        @Override protected void formatFooter() { System.out.println("[Excel] Footer with sheet summaries"); }
        @Override protected void saveReport() { System.out.println("[Excel] Save as .xlsx (mock)"); }
    }

    static class HtmlReport extends ReportGenerator {
        @Override protected void fetchData() { System.out.println("[HTML] Fetching data for HTML"); }
        @Override protected void formatBody() { System.out.println("[HTML] Wrapping content in <div> and <p>"); }
        @Override protected void formatHeader() { System.out.println("[HTML] Inserting <head> with CSS"); }
        @Override protected boolean customerWantsSave() {
            boolean want = new Random().nextBoolean();
            System.out.println("[HTML] customerWantsSave? " + want);
            return want;
        }
        @Override protected void saveReport() { System.out.println("[HTML] Save as .html (mock)"); }
    }
    // 3) MEDIATOR PATTERN
    interface IMediator {
        void joinChannel(String channel, User user);
        void leaveChannel(String channel, User user);
        void sendMessage(String channel, User from, String message);
        void sendPrivateMessage(User from, User to, String message);
        void blockUser(String channel, User admin, User target);
        void createChannelIfMissing(String channel);
    }
    static class ChatMediator implements IMediator {
        private final Map<String, Set<User>> channels = new ConcurrentHashMap<>();
        private final Map<String, Set<User>> blocked = new ConcurrentHashMap<>();
        @Override
        public void createChannelIfMissing(String channel) {
            channels.computeIfAbsent(channel, k -> Collections.synchronizedSet(new HashSet<>()));
            blocked.computeIfAbsent(channel, k -> Collections.synchronizedSet(new HashSet<>()));
        }

        @Override
        public void joinChannel(String channel, User user) {
            createChannelIfMissing(channel);
            Set<User> set = channels.get(channel);
            if (set.add(user)) {
                broadcastSystemMessage(channel, user.getName() + " joined the channel.");
            }
        }

        @Override
        public void leaveChannel(String channel, User user) {
            Set<User> set = channels.get(channel);
            if (set != null && set.remove(user)) {
                broadcastSystemMessage(channel, user.getName() + " left the channel.");
            }
        }

        @Override
        public void sendMessage(String channel, User from, String message) {
            Set<User> set = channels.get(channel);
            if (set == null) {
                System.out.println("[Mediator] Channel " + channel + " does not exist.");
                return;
            }
            Set<User> blockedSet = blocked.get(channel);
            if (blockedSet != null && blockedSet.contains(from)) {
                System.out.println("[Mediator] User " + from.getName() + " is blocked in channel " + channel);
                return;
            }
            for (User u : set) {
                if (!u.equals(from)) u.receive(channel, from.getName(), message);
            }
        }

        @Override
        public void sendPrivateMessage(User from, User to, String message) {
            to.receivePrivate(from.getName(), message);
        }
        @Override
        public void blockUser(String channel, User admin, User target) {
            createChannelIfMissing(channel);
            blocked.get(channel).add(target);
            broadcastSystemMessage(channel, target.getName() + " was blocked by " + admin.getName());
        }
        private void broadcastSystemMessage(String channel, String text) {
            Set<User> set = channels.get(channel);
            if (set == null) return;
            for (User u : set) u.receiveSystem(channel, text);
        }
    }

    static class User {
        private final String name;
        private IMediator mediator;
        public User(String name) { this.name = name; }
        public String getName() { return name; }
        public void setMediator(IMediator m) { this.mediator = m; }

        public void join(String channel) {
            mediator.joinChannel(channel, this);
        }
        public void leave(String channel) {
            mediator.leaveChannel(channel, this);
        }
        public void send(String channel, String msg) {
            mediator.sendMessage(channel, this, msg);
        }
        public void sendPrivate(User to, String msg) {
            mediator.sendPrivateMessage(this, to, msg);
        }
        public void receive(String channel, String from, String msg) {
            System.out.println("[" + channel + "] " + from + " -> " + name + ": " + msg);
        }
        public void receivePrivate(String from, String msg) {
            System.out.println("[Private] " + from + " -> " + name + ": " + msg);
        }
        public void receiveSystem(String channel, String msg) {
            System.out.println("[System][" + channel + "] " + msg);
        }
    }
    // MAIN — демонстрация всех паттернов
    public static void main(String[] args) {
        System.out.println("=== PatternsModule07 Demo ===\n");
        System.out.println(">> COMMAND PATTERN: Smart Home Demo");
        Light livingLight = new Light("Living Room");
        AirConditioner ac = new AirConditioner("Bedroom");
        Television tv = new Television("Living Room");
        RemoteControl remote = new RemoteControl();
        remote.setCommand(1, new LightOnCommand(livingLight));
        remote.setCommand(2, new LightOffCommand(livingLight));
        remote.setCommand(3, new ACOnCommand(ac));
        remote.setCommand(4, new ACSetTempCommand(ac, 21));
        remote.setCommand(5, new TVOnCommand(tv));
        remote.setCommand(6, new TVSetChannelCommand(tv, 7));
        remote.press(1); // light on
        remote.press(3); // ac on
        remote.press(4); // set temp 21
        remote.press(5); // tv on
        remote.press(6); // tv channel 7
        System.out.println("\n[Remote] Undo 3 commands:");
        remote.pressUndo();
        remote.pressUndo();
        remote.pressUndo();
        System.out.println("\n[Remote] Redo 2 commands:");
        remote.pressRedo();
        remote.pressRedo();
        System.out.println("\n[Remote] Creating macro: Movie Mode");
        List<ICommand> movieCommands = Arrays.asList(
                new LightOffCommand(livingLight),
                new TVOnCommand(tv),
                new TVSetChannelCommand(tv, 3),
                new ACSetTempCommand(ac, 22)
        );
        remote.setMacro(10, movieCommands);
        remote.press(10);
        System.out.println("[Remote] Undo macro:");
        remote.pressUndo();
        System.out.println();
        System.out.println(">> TEMPLATE METHOD PATTERN: Report Generation Demo");
        ReportGenerator pdf = new PdfReport();
        ReportGenerator excel = new ExcelReport();
        ReportGenerator html = new HtmlReport();

        System.out.println("\nGenerating PDF report:");
        pdf.generateReport();

        System.out.println("\nGenerating Excel report:");
        excel.generateReport();

        System.out.println("\nGenerating HTML report:");
        html.generateReport();
        System.out.println("\n>> MEDIATOR PATTERN: Chat System Demo");
        ChatMediator mediator = new ChatMediator();

        User alice = new User("Alice");
        User bob = new User("Bob");
        User carol = new User("Carol");
        alice.setMediator(mediator);
        bob.setMediator(mediator);
        carol.setMediator(mediator);
        mediator.joinChannel("sports", alice);
        mediator.joinChannel("sports", bob);
        mediator.joinChannel("music", carol);
        mediator.joinChannel("music", alice);
        alice.send("sports", "Hello team! Who watched the game?");
        bob.send("sports", "I did! Great match.");
        alice.send("music", "Anyone heard the new album?");
        carol.send("music", "Yes, it's amazing!");
        alice.sendPrivate(bob, "Hey Bob, let's meet later.");
        System.out.println("\n[Moderator action] Alice blocks Carol in music channel.");
        mediator.blockUser("music", alice, carol);
        carol.send("music", "Why can't I post?");
        carol.sendPrivate(alice, "I can still PM you?");
        System.out.println("\nDemo complete.");
    }
}
