import java.util.*;

// ===============================
// 1. ПАТТЕРН: СТРАТЕГИЯ (Strategy)
// ===============================

// Интерфейс стратегии оплаты
interface PaymentStrategy {
    void pay(double amount);
}

// Реализация 1: Оплата банковской картой
class CreditCardPayment implements PaymentStrategy {
    @Override
    public void pay(double amount) {
        System.out.println("💳 Оплата " + amount + " тенге через банковскую карту успешно выполнена.");
    }
}

// Реализация 2: Оплата через PayPal
class PayPalPayment implements PaymentStrategy {
    @Override
    public void pay(double amount) {
        System.out.println("💻 Оплата " + amount + " тенге через PayPal успешно завершена.");
    }
}

// Реализация 3: Оплата криптовалютой
class CryptoPayment implements PaymentStrategy {
    @Override
    public void pay(double amount) {
        System.out.println("🪙 Оплата " + amount + " тенге с помощью криптовалюты прошла успешно.");
    }
}

// Контекст, использующий стратегию оплаты
class PaymentContext {
    private PaymentStrategy paymentStrategy;

    public void setPaymentStrategy(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }

    public void executePayment(double amount) {
        if (paymentStrategy == null) {
            System.out.println("⚠️ Способ оплаты не выбран!");
        } else {
            paymentStrategy.pay(amount);
        }
    }
}

// ===============================
// 2. ПАТТЕРН: НАБЛЮДАТЕЛЬ (Observer)
// ===============================

// Интерфейс наблюдателя
interface Observer {
    void update(String currency, double rate);
}

// Интерфейс субъекта
interface Subject {
    void attach(Observer observer);
    void detach(Observer observer);
    void notifyObservers(String currency, double rate);
}

// Конкретный субъект — Курсы валют
class CurrencyExchange implements Subject {
    private List<Observer> observers = new ArrayList<>();

    @Override
    public void attach(Observer observer) {
        observers.add(observer);
    }

    @Override
    public void detach(Observer observer) {
        observers.remove(observer);
    }

    @Override
    public void notifyObservers(String currency, double rate) {
        for (Observer observer : observers) {
            observer.update(currency, rate);
        }
    }

    // Метод изменения курса
    public void setRate(String currency, double rate) {
        System.out.println("\n💰 Новый курс: " + currency + " = " + rate);
        notifyObservers(currency, rate);
    }
}

// Конкретные наблюдатели
class BankDisplay implements Observer {
    @Override
    public void update(String currency, double rate) {
        System.out.println("🏦 [Банк] получил обновление: " + currency + " = " + rate);
    }
}

class MobileAppDisplay implements Observer {
    @Override
    public void update(String currency, double rate) {
        System.out.println("📱 [Мобильное приложение] обновило курс: " + currency + " = " + rate);
    }
}

class NewsAgencyDisplay implements Observer {
    @Override
    public void update(String currency, double rate) {
        System.out.println("📰 [Новостное агентство] сообщает: " + currency + " теперь " + rate);
    }
}

// ===============================
// 3. КЛИЕНТСКИЙ КОД
// ===============================

public class CombinedPatternsApp {
    public static void main(String[] args) {

        System.out.println("=== 💡 ПАТТЕРН СТРАТЕГИЯ (СПОСОБЫ ОПЛАТЫ) ===\n");

        PaymentContext payment = new PaymentContext();

        payment.setPaymentStrategy(new CreditCardPayment());
        payment.executePayment(15000);

        payment.setPaymentStrategy(new PayPalPayment());
        payment.executePayment(23000);

        payment.setPaymentStrategy(new CryptoPayment());
        payment.executePayment(50000);

        System.out.println("\n=== 🔔 ПАТТЕРН НАБЛЮДАТЕЛЬ (КУРСЫ ВАЛЮТ) ===\n");

        CurrencyExchange exchange = new CurrencyExchange();

        BankDisplay bank = new BankDisplay();
        MobileAppDisplay mobile = new MobileAppDisplay();
        NewsAgencyDisplay news = new NewsAgencyDisplay();

        exchange.attach(bank);
        exchange.attach(mobile);
        exchange.attach(news);

        exchange.setRate("USD/KZT", 475.5);
        exchange.setRate("EUR/KZT", 505.2);

        exchange.detach(news); // Убираем одно наблюдение
        exchange.setRate("USD/KZT", 480.0);

        System.out.println("\n✅ Программа успешно завершена!");
    }
}
