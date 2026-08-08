def celsius_to_fahrenheit(c):
    return (c * 9/5) + 32

def celsius_to_kelvin(c):
    return c + 273.15

def fahrenheit_to_celsius(f):
    return (f - 32) * 5/9

def fahrenheit_to_kelvin(f):
    return (f - 32) * 5/9 + 273.15

def kelvin_to_celsius(k):
    return k - 273.15

def kelvin_to_fahrenheit(k):
    return (k - 273.15) * 9/5 + 32

def main():
    print("=== Temperature Converter ===")
    
    # 1. Get the starting unit
    print("\nSupported units: C (Celsius), F (Fahrenheit), K (Kelvin)")
    from_unit = input("Enter current unit: ").strip().upper()
    
    if from_unit not in ['C', 'F', 'K']:
        print("Error: Invalid unit entered. Please choose C, F, or K.")
        return

    # 2. Get the temperature value with safety checking
    try:
        temp = float(input(f"Enter temperature value in °{from_unit}: "))
    except ValueError:
        print("Error: Please enter a valid number, not text.")
        return

    # 3. Perform and print conversions
    print(f"\n--- Conversions for {temp}°{from_unit} ---")
    if from_unit == 'C':
        print(f"Fahrenheit: {celsius_to_fahrenheit(temp):.2f}°F")
        print(f"Kelvin:     {celsius_to_kelvin(temp):.2f}K")
    elif from_unit == 'F':
        print(f"Celsius:    {fahrenheit_to_celsius(temp):.2f}°C")
        print(f"Kelvin:     {fahrenheit_to_kelvin(temp):.2f}K")
    elif from_unit == 'K':
        if temp < 0:
            print("Warning: Absolute zero is 0K. Values below 0K are physically impossible.")
        print(f"Celsius:    {kelvin_to_celsius(temp):.2f}°C")
        print(f"Fahrenheit: {kelvin_to_fahrenheit(temp):.2f}°F")

if __name__ == "__main__":
    main()
    
