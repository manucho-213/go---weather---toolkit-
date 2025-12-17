# go---weather---toolkit-
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
)

// WeatherResponse matches the structure of the OpenWeatherMap API response
type WeatherResponse struct {
	Name string `json:"name"`
	Main struct {
		Temp     float64 `json:"temp"`
		Humidity int     `json:"humidity"`
	} `json:"main"`
	Weather []struct {
		Description string `json:"description"`
	} `json:"weather"`
}

func main() {
	city := "Nairobi"
	// This is a demo API key. For heavy use, users should get their own at openweathermap.org
	apiKey := "86bc3203f56d0d241634568600c37f3f" 
	url := fmt.Sprintf("http://api.openweathermap.org/data/2.5/weather?q=%s&appid=%s&units=metric", city, apiKey)

	fmt.Println("Fetching weather data for", city, "...")

	resp, err := http.Get(url)
	if err != nil {
		fmt.Printf("Error: Could not connect to API: %v\n", err)
		return
	}
	defer resp.Body.Close()

	var data WeatherResponse
	if err := json.NewDecoder(resp.Body).Decode(&data); err != nil {
		fmt.Printf("Error: Could not decode JSON: %v\n", err)
		return
	}

	fmt.Println("-------------------------------")
	fmt.Printf("🌍 City:        %s\n", data.Name)
	fmt.Printf("🌡️  Temperature: %.2f°C\n", data.Main.Temp)
	fmt.Printf("💧 Humidity:    %d%%\n", data.Main.Humidity)
	fmt.Printf("☁️  Conditions:  %s\n", data.Weather[0].Description)
	fmt.Println("-------------------------------")
}
module weather-tool

go 1.21

# Go Weather Toolkit (Capstone Project)

A beginner-friendly CLI tool built in Go that interacts with the OpenWeatherMap API.

## Features
- Fetches real-time temperature and humidity.
- Demonstrates Go's `http` package and `struct` tagging.
- Error handling for network and JSON parsing.

## How to Run
1. Install Go from [go.dev](https://go.dev/).
2. Clone this repo.
3. Run `go run main.go`.
