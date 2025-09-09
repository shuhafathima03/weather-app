city = "Bangalore"
temperature_celsius = 28
humidity = 65
condition = "partly cloudy"
wind_speed = 12
min_temp = 24
max_temp = 32
sunrise = "06:10 AM"
sunset = "06:45 PM"

def celsius_to_fahrenheit(celsius):
    return (celsius * 9/5) + 32

print("========== Weather Report ==========")
print(f"City: {city}")
print(f"Temperature: {temperature_celsius}°C ({celsius_to_fahrenheit(temperature_celsius)}°F)")
print(f"Min Temperature: {min_temp}°C ({celsius_to_fahrenheit(min_temp)}°F)")
print(f"Max Temperature: {max_temp}°C ({celsius_to_fahrenheit(max_temp)}°F)")
print(f"Humidity: {humidity}%")
print(f"Condition: {condition}")
print(f"Wind Speed: {wind_speed} km/h")
print(f"Sunrise: {sunrise}")
print(f"Sunset: {sunset}")
print("====================================")

forecast = [
    {"day": "Tomorrow", "temp": 29, "condition": "sunny"},
    {"day": "Day After Tomorrow", "temp": 30, "condition": "scattered clouds"},
    {"day": "In 3 Days", "temp": 27, "condition": "light rain"},
]

print("\n--- 3 Day Forecast ---")
for f in forecast:
    print(f"{f['day']}: {f['temp']}°C ({celsius_to_fahrenheit(f['temp'])}°F), {f['condition']}")
