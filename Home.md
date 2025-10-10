import java.io.*;
import java.util.*;

class ConfigurationManager {
    private static volatile ConfigurationManager instance;
    private final Map<String, String> settings;

    private ConfigurationManager() {
        settings = new HashMap<>();
    }

    public static ConfigurationManager getInstance() {
        if (instance == null) {
            synchronized (ConfigurationManager.class) {
                if (instance == null) {
                    instance = new ConfigurationManager();
                }
            }
        }
        return instance;
    }

    public void loadFromFile(String filePath) {
        try (BufferedReader reader = new BufferedReader(new FileReader(filePath))) {
            settings.clear();
            String line;
            while ((line = reader.readLine()) != null) {
                String[] parts = line.split("=", 2);
                if (parts.length == 2) {
                    settings.put(parts[0], parts[1]);
                }
            }
        } catch (IOException e) {
            System.out.println("Error loading config: " + e.getMessage());
        }
    }

    public void saveToFile(String filePath) {
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(filePath))) {
            for (Map.Entry<String, String> entry : settings.entrySet()) {
                writer.write(entry.getKey() + "=" + entry.getValue());
                writer.newLine();
            }
        } catch (IOException e) {
            System.out.println("Error saving config: " + e.getMessage());
        }
    }

    public String getSetting(String key) {
        return settings.get(key);
    }

    public void setSetting(String key, String value) {
        settings.put(key, value);
    }
}

class Report {
    private String header;
    private String content;
    private String footer;

    public void setHeader(String header) {
        this.header = header;
    }

    public void setContent(String content) {
        this.content = content;
    }

    public void setFooter(String footer) {
        this.footer = footer;
    }

    public void display() {
        System.out.println("----- Report Start -----");
        if (header != null) System.out.println("Header: " + header);
        if (content != null) System.out.println("Content: " + content);
        if (footer != null) System.out.println("Footer: " + footer);
        System.out.println("----- Report End -----\n");
    }
}

interface IReportBuilder {
    void setHeader(String header);
    void setContent(String content);
    void setFooter(String footer);
    Report getReport();
}

class TextReportBuilder implements IReportBuilder {
    private final Report report = new Report();

    public void setHeader(String header) {
        report.setHeader(header);
    }

    public void setContent(String content) {
        report.setContent(content);
    }

    public void setFooter(String footer) {
        report.setFooter(footer);
    }

    public Report getReport() {
        return report;
    }
}

class HtmlReportBuilder implements IReportBuilder {
    private final Report report = new Report();

    public void setHeader(String header) {
        report.setHeader("<h1>" + header + "</h1>");
    }

    public void setContent(String content) {
        report.setContent("<p>" + content + "</p>");
    }

    public void setFooter(String footer) {
        report.setFooter("<footer>" + footer + "</footer>");
    }

    public Report getReport() {
        return report;
    }
}

class ReportDirector {
    public void constructReport(IReportBuilder builder, String header, String content, String footer) {
        builder.setHeader(header);
        builder.setContent(content);
        builder.setFooter(footer);
    }
}

public class Main {
    public static void main(String[] args) {
        // ---- Singleton demo ----
        ConfigurationManager config = ConfigurationManager.getInstance();
        config.setSetting("AppName", "Transport System");
        config.setSetting("Version", "1.0");

        config.saveToFile("config.txt");

        ConfigurationManager config2 = ConfigurationManager.getInstance();
        config2.loadFromFile("config.txt");
        System.out.println("Config AppName: " + config2.getSetting("AppName"));
        System.out.println("Config Version: " + config2.getSetting("Version"));

        ReportDirector director = new ReportDirector();

        IReportBuilder textBuilder = new TextReportBuilder();
        director.constructReport(textBuilder, "Daily Report", "This is the content of the text report", "Footer text");
        Report textReport = textBuilder.getReport();
        textReport.display();

        IReportBuilder htmlBuilder = new HtmlReportBuilder();
        director.constructReport(htmlBuilder, "HTML Report", "This is HTML content", "HTML footer");
        Report htmlReport = htmlBuilder.getReport();
        htmlReport.display();
    }
}
