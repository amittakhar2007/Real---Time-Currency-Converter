package com.currencyconverter;

import com.currencyconverter.model.Currency;
import com.currencyconverter.model.ConversionResult;
import com.currencyconverter.service.CurrencyExchangeService;
import java.util.*;
import java.util.stream.Collectors;

/**
 * Main Currency Converter Application
 * Console-based interface for currency conversion
 * Supports 159 world currencies with real-time exchange rates
 */
public class CurrencyConverter {
    
    private static final CurrencyExchangeService exchangeService = new CurrencyExchangeService();
    private static final Scanner scanner = new Scanner(System.in);
    
    public static void main(String[] args) {
        System.out.println("=======================================================");
        System.out.println("       WORLD CURRENCY CONVERTER (159 Currencies)      ");
        System.out.println("=======================================================");
        System.out.println("Welcome to the comprehensive currency conversion tool!");
        System.out.println("This application supports 159 world currencies including:");
        System.out.println("• Major currencies (USD, EUR, GBP, JPY, CNY, etc.)");
        System.out.println("• Emerging markets (INR, BRL, ZAR, TRY, etc.)");
        System.out.println("• Cryptocurrencies (BTC)");
        System.out.println("• Precious metals (XAU - Gold, XAG - Silver)");
        System.out.println("• Regional currencies (XAF, XOF, XPF, etc.)");
        System.out.println("=======================================================");
        
        while (true) {
            try {
                displayMainMenu();
                int choice = getIntInput("Enter your choice: ");
                
                switch (choice) {
                    case 1:
                        performCurrencyConversion();
                        break;
                    case 2:
                        viewAllCurrencies();
                        break;
                    case 3:
                        viewExchangeRates();
                        break;
                    case 4:
                        searchCurrencies();
                        break;
                    case 5:
                        showPopularConversions();
                        break;
                    case 6:
                        System.out.println("Thank you for using Currency Converter!");
                        System.exit(0);
                        break;
                    default:
                        System.out.println("Invalid choice! Please select 1-6.");
                }
                
                System.out.println("\nPress Enter to continue...");
                scanner.nextLine();
                
            } catch (Exception e) {
                System.err.println("Error: " + e.getMessage());
                System.out.println("Please try again.\n");
            }
        }
    }
    
    private static void displayMainMenu() {
        System.out.println("\n=== MAIN MENU ===");
        System.out.println("1. 💱 Convert Currency");
        System.out.println("2. 🌍 View All Currencies");
        System.out.println("3. 📊 View Exchange Rates");
        System.out.println("4. 🔍 Search Currencies");
        System.out.println("5. ⭐ Popular Conversions");
        System.out.println("6. 🚪 Exit");
        System.out.println("==================");
    }
    
    private static void performCurrencyConversion() {
        System.out.println("\n=== CURRENCY CONVERSION ===");
        
        // Get amount
        double amount = getDoubleInput("Enter amount to convert: ");
        if (amount < 0) {
            System.out.println("Amount cannot be negative!");
            return;
        }
        
        // Get source currency
        String fromCurrency = getCurrencyInput("Enter source currency code (e.g., USD): ");
        if (!exchangeService.isValidCurrency(fromCurrency)) {
            System.out.println("Invalid source currency: " + fromCurrency);
            return;
        }
        
        // Get target currency
        String toCurrency = getCurrencyInput("Enter target currency code (e.g., EUR): ");
        if (!exchangeService.isValidCurrency(toCurrency)) {
            System.out.println("Invalid target currency: " + toCurrency);
            return;
        }
        
        // Perform conversion
        try {
            ConversionResult result = exchangeService.convertCurrency(amount, fromCurrency, toCurrency);
            
            Currency fromCurr = exchangeService.getCurrency(fromCurrency);
            Currency toCurr = exchangeService.getCurrency(toCurrency);
            
            System.out.println("\n=== CONVERSION RESULT ===");
            System.out.printf("From: %s %s - %s%n", fromCurr.getFlag(), fromCurr.getCode(), fromCurr.getName());
            System.out.printf("To:   %s %s - %s%n", toCurr.getFlag(), toCurr.getCode(), toCurr.getName());
            System.out.println("========================");
            System.out.printf("%.2f %s = %.2f %s%n", 
                result.getOriginalAmount(), result.getFromCurrency(),
                result.getConvertedAmount(), result.getToCurrency());
            System.out.printf("Exchange Rate: 1 %s = %.6f %s%n", 
                result.getFromCurrency(), result.getExchangeRate(), result.getToCurrency());
            System.out.println("Conversion Time: " + result.getTimestamp());
            System.out.println("========================");
            
        } catch (Exception e) {
            System.err.println("Conversion failed: " + e.getMessage());
        }
    }
    
    private static void viewAllCurrencies() {
        System.out.println("\n=== ALL SUPPORTED CURRENCIES (159) ===");
        
        Collection<Currency> currencies = exchangeService.getSupportedCurrencies();
        List<Currency> sortedCurrencies = currencies.stream()
            .sorted(Comparator.comparing(Currency::getCode))
            .collect(Collectors.toList());
        
        int count = 0;
        for (Currency currency : sortedCurrencies) {
            System.out.printf("%-4s %s %-25s %s%n", 
                currency.getCode(), 
                currency.getFlag(),
                currency.getName(),
                currency.getSymbol());
            count++;
            
            // Pause every 20 currencies for readability
            if (count % 20 == 0) {
                System.out.println("\n--- Press Enter to see more currencies ---");
                scanner.nextLine();
            }
        }
        
        System.out.println("\nTotal currencies supported: " + currencies.size());
    }
    
    private static void viewExchangeRates() {
        System.out.println("\n=== EXCHANGE RATES ===");
        
        String baseCurrency = getCurrencyInput("Enter base currency (e.g., USD): ");
        if (!exchangeService.isValidCurrency(baseCurrency)) {
            System.out.println("Invalid currency: " + baseCurrency);
            return;
        }
        
        Currency baseCurr = exchangeService.getCurrency(baseCurrency);
        System.out.printf("\nExchange rates for %s %s - %s:%n", 
            baseCurr.getFlag(), baseCurr.getCode(), baseCurr.getName());
        System.out.println("================================================");
        
        try {
            Map<String, Double> rates = exchangeService.getAllRatesForCurrency(baseCurrency);
            
            // Show top 20 popular currencies first
            String[] popularCurrencies = {"EUR", "GBP", "JPY", "CNY", "INR", "AUD", "CAD", "CHF", 
                                        "KRW", "MXN", "BRL", "RUB", "ZAR", "TRY", "SGD", "HKD", 
                                        "NOK", "SEK", "DKK", "PLN"};
            
            System.out.println("=== POPULAR CURRENCIES ===");
            for (String code : popularCurrencies) {
                if (rates.containsKey(code) && !code.equals(baseCurrency.toUpperCase())) {
                    Currency targetCurr = exchangeService.getCurrency(code);
                    System.out.printf("1 %s = %.6f %s %s%n", 
                        baseCurrency.toUpperCase(), rates.get(code), code, targetCurr.getFlag());
                }
            }
            
            String viewAll = getStringInput("\nView all exchange rates? (y/n): ");
            if (viewAll.toLowerCase().startsWith("y")) {
                System.out.println("\n=== ALL EXCHANGE RATES ===");
                rates.entrySet().stream()
                    .sorted(Map.Entry.comparingByKey())
                    .forEach(entry -> {
                        Currency targetCurr = exchangeService.getCurrency(entry.getKey());
                        System.out.printf("1 %s = %.6f %s %s%n", 
                            baseCurrency.toUpperCase(), entry.getValue(), 
                            entry.getKey(), targetCurr.getFlag());
                    });
            }
            
        } catch (Exception e) {
            System.err.println("Failed to get exchange rates: " + e.getMessage());
        }
    }
    
    private static void searchCurrencies() {
        System.out.println("\n=== SEARCH CURRENCIES ===");
        
        String searchTerm = getStringInput("Enter currency code or name to search: ");
        Collection<Currency> currencies = exchangeService.getSupportedCurrencies();
        
        List<Currency> matches = currencies.stream()
            .filter(c -> c.getCode().toLowerCase().contains(searchTerm.toLowerCase()) ||
                        c.getName().toLowerCase().contains(searchTerm.toLowerCase()))
            .sorted(Comparator.comparing(Currency::getCode))
            .collect(Collectors.toList());
        
        if (matches.isEmpty()) {
            System.out.println("No currencies found matching: " + searchTerm);
        } else {
            System.out.println("\nSearch results for: " + searchTerm);
            System.out.println("================================");
            for (Currency currency : matches) {
                System.out.printf("%s %s - %s (%s)%n", 
                    currency.getFlag(), currency.getCode(), 
                    currency.getName(), currency.getSymbol());
            }
            System.out.println("\nFound " + matches.size() + " matching currencies.");
        }
    }
    
    private static void showPopularConversions() {
        System.out.println("\n=== POPULAR CURRENCY CONVERSIONS ===");
        
        String[][] popularPairs = {
            {"USD", "EUR"}, {"USD", "GBP"}, {"USD", "JPY"}, {"USD", "CNY"},
            {"EUR", "GBP"}, {"EUR", "JPY"}, {"GBP", "JPY"}, {"USD", "INR"},
            {"USD", "CAD"}, {"USD", "AUD"}, {"EUR", "CHF"}, {"USD", "KRW"}
        };
        
        System.out.println("Exchange rates for popular currency pairs:");
        System.out.println("==========================================");
        
        for (String[] pair : popularPairs) {
            try {
                double rate = exchangeService.getExchangeRate(pair[0], pair[1]);
                Currency fromCurr = exchangeService.getCurrency(pair[0]);
                Currency toCurr = exchangeService.getCurrency(pair[1]);
                
                System.out.printf("1 %s %s = %.4f %s %s%n", 
                    pair[0], fromCurr.getFlag(), rate, pair[1], toCurr.getFlag());
            } catch (Exception e) {
                System.err.println("Error getting rate for " + pair[0] + "/" + pair[1]);
            }
        }
        
        // Show some cryptocurrency and precious metals
        System.out.println("\n=== SPECIAL CURRENCIES ===");
        try {
            double btcRate = exchangeService.getExchangeRate("BTC", "USD");
            double goldRate = exchangeService.getExchangeRate("XAU", "USD");
            double silverRate = exchangeService.getExchangeRate("XAG", "USD");
            
            System.out.printf("1 BTC 🟡 = %.2f USD 🇺🇸%n", btcRate);
            System.out.printf("1 XAU 🟨 = %.2f USD 🇺🇸 (Gold)%n", goldRate);
            System.out.printf("1 XAG ⚪ = %.2f USD 🇺🇸 (Silver)%n", silverRate);
        } catch (Exception e) {
            System.err.println("Error getting special currency rates");
        }
    }
    
    // Utility methods for input handling
    private static String getStringInput(String prompt) {
        System.out.print(prompt);
        return scanner.nextLine().trim();
    }
    
    private static String getCurrencyInput(String prompt) {
        return getStringInput(prompt).toUpperCase();
    }
    
    private static double getDoubleInput(String prompt) {
        while (true) {
            try {
                System.out.print(prompt);
                String input = scanner.nextLine().trim();
                return Double.parseDouble(input);
            } catch (NumberFormatException e) {
                System.out.println("Invalid number format. Please try again.");
            }
        }
    }
    
    private static int getIntInput(String prompt) {
        while (true) {
            try {
                System.out.print(prompt);
                String input = scanner.nextLine().trim();
                return Integer.parseInt(input);
            } catch (NumberFormatException e) {
                System.out.println("Invalid number format. Please try again.");
            }
        }
    }
}
