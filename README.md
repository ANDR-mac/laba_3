abstract class Product {
    protected String name;
    protected double basePrice;
    protected DiscountStrategy discountStrategy;

    public Product(String name, double basePrice, DiscountStrategy discountStrategy) {
        if (name == null || name.trim().isEmpty()) {
            throw new IllegalArgumentException("Наименование товара не может быть пустым");
        }
        if (basePrice < 0 || basePrice > 1000000) {
            throw new IllegalArgumentException("Базовая цена не может быть отрицательной или больше 1 000 000");
        }
        this.name = name;
        this.basePrice = basePrice;
        this.discountStrategy = discountStrategy;
    }

    public String getName() {
        return name;
    }

    public double getBasePrice() {
        return basePrice;
    }

    public double getFinalPrice() {
        return discountStrategy.applyDiscount(basePrice);
    }

    public String toString() {
        return String.format("Товар: %s, Базовая цена: %.2f, Итоговая цена: %.2f",
                name, basePrice, getFinalPrice());
    }
}

interface DiscountStrategy {
    double applyDiscount(double price);
}

class NoDiscountStrategy implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price;
    }
}

class PercentageDiscountStrategy implements DiscountStrategy {
    private final double discountPercent;

    public PercentageDiscountStrategy(double discountPercent) {
        if (discountPercent < 0 || discountPercent > 100) {
            throw new IllegalArgumentException("Скидка должна быть в диапазоне от 0% до 100%");
        }
        this.discountPercent = discountPercent;
    }

    public double applyDiscount(double price) {
        if (price < 0) {
            throw new IllegalArgumentException("Цена не может быть отрицательной");
        }
        return price * (1 - discountPercent / 100.0);
    }
}

class RegularProduct extends Product {
    public RegularProduct(String name, double basePrice) {
        super(name, basePrice, new NoDiscountStrategy());
    }
}

class DiscountedProduct extends Product {
    public DiscountedProduct(String name, double basePrice, double discountPercent) {
        super(name, basePrice, new PercentageDiscountStrategy(discountPercent));
    }
}

class Shop {
    private Product[] products;
    private int size;
    private static final int INITIAL_CAPACITY = 10;

    public Shop() {
        products = new Product[INITIAL_CAPACITY];
        size = 0;
    }

    private void ensureCapacity() {
        if (size >= products.length) {
            Product[] newArray = new Product[products.length * 2];
            for (int i = 0; i < size; i++) {
                newArray[i] = products[i];
            }
            products = newArray;
        }
    }

    public void addRegularProduct(String name, double price) {
        ensureCapacity();
        products[size] = new RegularProduct(name, price);
        size++;
    }

    public void addDiscountedProduct(String name, double price, double discountPercent) {
        ensureCapacity();
        products[size] = new DiscountedProduct(name, price, discountPercent);
        size++;
    }

    public Product findCheapestProduct() {
        if (size == 0) {
            throw new IllegalStateException("Магазин пуст. Невозможно найти самый дешёвый товар.");
        }

        Product cheapest = products[0];
        for (int i = 1; i < size; i++) {
            if (products[i].getFinalPrice() < cheapest.getFinalPrice()) {
                cheapest = products[i];
            }
        }
        return cheapest;
    }

    public void printAllProducts() {
        if (size == 0) {
            System.out.println("Магазин пуст.");
            return;
        }
        for (int i = 0; i < size; i++) {
            System.out.println(products[i]);
        }
    }
}

class InternetShop {
    public static void main(String[] args) {
        Shop shop = new Shop();

        try {
            shop.addRegularProduct("Хлеб", 50.0);
            shop.addRegularProduct("Молоко", 80.0);
            shop.addDiscountedProduct("Ноутбук", 50000.0, 10.0); // 10% скидка
            shop.addDiscountedProduct("Чайник", 2000.0, 25.0);  // 25% скидка

            System.out.println("Все товары:");
            shop.printAllProducts();

            Product cheapest = shop.findCheapestProduct();
            System.out.println("\nСамый дешёвый товар:");
            System.out.println(cheapest);

        } catch (IllegalArgumentException | IllegalStateException e) {
            System.err.println("Ошибка: " + e.getMessage());
        }
    }
}
