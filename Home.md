interface Beverage {
    String getDescription();
    double cost();
}

class Espresso implements Beverage {
    public String getDescription() { return "Espresso"; }
    public double cost() { return 800; }
}

class Tea implements Beverage {
    public String getDescription() { return "Tea"; }
    public double cost() { return 500; }
}

class Latte implements Beverage {
    public String getDescription() { return "Latte"; }
    public double cost() { return 900; }
}

class Mocha implements Beverage {
    public String getDescription() { return "Mocha"; }
    public double cost() { return 1000; }
}

abstract class BeverageDecorator implements Beverage {
    protected Beverage beverage;
    public BeverageDecorator(Beverage beverage) { this.beverage = beverage; }
}

class Milk extends BeverageDecorator {
    public Milk(Beverage beverage) { super(beverage); }
    public String getDescription() { return beverage.getDescription() + ", Milk"; }
    public double cost() { return beverage.cost() + 100; }
}

class Sugar extends BeverageDecorator {
    public Sugar(Beverage beverage) { super(beverage); }
    public String getDescription() { return beverage.getDescription() + ", Sugar"; }
    public double cost() { return beverage.cost() + 50; }
}

class WhippedCream extends BeverageDecorator {
    public WhippedCream(Beverage beverage) { super(beverage); }
    public String getDescription() { return beverage.getDescription() + ", Whipped Cream"; }
    public double cost() { return beverage.cost() + 150; }
}

class Syrup extends BeverageDecorator {
    public Syrup(Beverage beverage) { super(beverage); }
    public String getDescription() { return beverage.getDescription() + ", Syrup"; }
    public double cost() { return beverage.cost() + 120; }
}

interface IPaymentProcessor {
    void processPayment(double amount);
}

class PayPalPaymentProcessor implements IPaymentProcessor {
    public void processPayment(double amount) {
        System.out.println("Payment of " + amount + " processed via PayPal.");
    }
}

class StripePaymentService {
    public void makeTransaction(double totalAmount) {
        System.out.println("Payment of " + totalAmount + " processed via Stripe.");
    }
}

class StripePaymentAdapter implements IPaymentProcessor {
    private StripePaymentService stripeService;
    public StripePaymentAdapter(StripePaymentService stripeService) {
        this.stripeService = stripeService;
    }
    public void processPayment(double amount) {
        stripeService.makeTransaction(amount);
    }
}

class QazPayService {
    public void pay(double sum) {
        System.out.println("Payment of " + sum + " processed via QazPay.");
    }
}

class QazPayAdapter implements IPaymentProcessor {
    private QazPayService qazPay;
    public QazPayAdapter(QazPayService qazPay) {
        this.qazPay = qazPay;
    }
    public void processPayment(double amount) {
        qazPay.pay(amount);
    }
}

public class Main {
    public static void main(String[] args) {
        Beverage beverage = new Espresso();
        beverage = new Milk(new Sugar(new WhippedCream(beverage)));
        System.out.println("Order: " + beverage.getDescription());
        System.out.println("Total: " + beverage.cost() + " KZT\n");

        Beverage beverage2 = new Mocha();
        beverage2 = new Syrup(new Milk(new Sugar(beverage2)));
        System.out.println("Order: " + beverage2.getDescription());
        System.out.println("Total: " + beverage2.cost() + " KZT\n");

        IPaymentProcessor paypal = new PayPalPaymentProcessor();
        IPaymentProcessor stripe = new StripePaymentAdapter(new StripePaymentService());
        IPaymentProcessor qazPay = new QazPayAdapter(new QazPayService());

        System.out.println("--- Payment via PayPal ---");
        paypal.processPayment(beverage.cost());

        System.out.println("--- Payment via Stripe ---");
        stripe.processPayment(beverage2.cost());

        System.out.println("--- Payment via QazPay ---");
        qazPay.processPayment(1500);
    }
}