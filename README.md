# DCIT 318: Programming II Assignment 2

This repository contains three C# console applications demonstrating different aspects of object-oriented programming:

## 1. InheritanceApp - Inheritance and Method Overriding

**Location:** `InheritanceApp/`

**Demonstrates:**
- Base class `Animal` with virtual method `MakeSound()`
- Derived classes `Dog` and `Cat` that override `MakeSound()`
- Polymorphism in action

**To run:**
```bash
cd InheritanceApp
dotnet run
```

**Expected Output:**
```
=== Inheritance and Method Overriding Demo ===
Animal: Some generic sound
Dog: Bark
Cat: Meow
```

## 2. AbstractApp - Abstract Classes and Methods

**Location:** `AbstractApp/`

**Demonstrates:**
- Abstract class `Shape` with abstract method `GetArea()`
- Derived classes `Circle` and `Rectangle` implementing `GetArea()`
- Abstract method implementation requirements

**To run:**
```bash
cd AbstractApp
dotnet run
```

**Expected Output:**
```
=== Abstract Classes and Methods Demo ===
Circle with radius 5.0 has area: 78.54
Rectangle with width 4.0 and height 6.0 has area: 24.00
```

## 3. InterfaceApp - Interfaces

**Location:** `InterfaceApp/`

**Demonstrates:**
- Interface `IMovable` with method `Move()`
- Classes `Car` and `Bicycle` implementing `IMovable`
- Interface implementation contracts

**To run:**
```bash
cd InterfaceApp
dotnet run
```

**Expected Output:**
```
=== Interfaces Demo ===
Car: Car is moving
Bicycle: Bicycle is moving
```

## Project Structure

```
dcit318-assignment2-11146250/
??? InheritanceApp/
?   ??? Program.cs
?   ??? InheritanceApp.csproj
??? AbstractApp/
?   ??? Program.cs
?   ??? AbstractApp.csproj
??? InterfaceApp/
?   ??? Program.cs
?   ??? InterfaceApp.csproj
??? README.md
```

## Requirements Met

? **Inheritance and Method Overriding:**
- Base class Animal with MakeSound() method
- Dog and Cat classes override MakeSound()
- Instances created and methods called in Main

? **Abstract Classes and Methods:**
- Abstract Shape class with abstract GetArea() method
- Circle and Rectangle classes implement GetArea()
- Areas calculated and displayed

? **Interfaces:**
- IMovable interface with Move() method
- Car and Bicycle classes implement IMovable
- Move() method called on instances

## Technologies Used

- C# 9.0
- .NET 9.0
- Console Applications