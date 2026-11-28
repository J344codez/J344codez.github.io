# Rental App

A Java Swing desktop app that calculates the cost of renting a vehicle. Pick a vehicle type, enter the number of days, and the app shows the total rental price.

![Rental App demo](demo.mp4)

## Features

- Choose from four vehicle types in a dropdown: Car, Bike, Truck and Insured Car
- Enter the number of rental days and get the total with one click
- Input validation: warns when the day count isn't a number or no vehicle is selected

| Vehicle | Daily rate | Extra |
| --- | --- | --- |
| Car | $70 | none |
| Bike | $5 | none |
| Truck | $120 | none |
| Insured Car | $70 | $100 flat insurance fee |

## How it's built

The project is a small exercise in object-oriented design:

- **Abstraction:** `Vehicle` is an abstract class with one abstract method, `rentTotal(int days)`.
- **Inheritance:** `Car`, `Bike`, `Truck` and `InsuredCar` each extend `Vehicle` and supply their own pricing.
- **Interfaces:** `InsuredCar` also implements `Insurable`, which adds `insuranceCost()`.
- **Polymorphism:** the Calculate button builds the selected vehicle as a `Vehicle` reference and calls `rentTotal()` without knowing which subclass it is.

```
Main.java          Entry point: opens the app window
RentalApp.java     Swing UI: dropdown, text field, Calculate button, result dialog
Vehicle.java       Abstract base class
Car.java  Bike.java  Truck.java  InsuredCar.java   Vehicle types and their pricing
Insurable.java     Interface for vehicles that carry insurance
```

## Run it

Requires Java 8 or newer.

```bash
git clone https://github.com/J344codez/Rental-App.git
cd Rental-App
javac *.java
java Main
```

Or open the folder in IntelliJ IDEA and run `Main`.
- Separate the pricing logic from the UI classes so it can be tested without opening a window

## Built with

Java, Swing, IntelliJ IDEA
