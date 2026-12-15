# Age Calculator API - PHP Package

Age Calculator converts a date of birth into exact age broken down by years, months, weeks, days, hours, minutes, and seconds. It also provides the age in written words and a countdown to the next birthday.

## Installation

Install via Composer:

```bash
composer require apiverve/agecalculator
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```php
<?php

require_once 'vendor/autoload.php';

use APIVerve\Agecalculator\Client;

// Initialize the client
$client = new Client('YOUR_API_KEY');

// Make a request
$response = $client->execute([
    'dob' => '1990-08-02',
    'timezone' => 'America/Chicago'
]);

// Print the response
print_r($response);
```


### Error Handling

```php
use APIVerve\Agecalculator\Client;
use APIVerve\Agecalculator\Exceptions\APIException;
use APIVerve\Agecalculator\Exceptions\ValidationException;

try {
    $response = $client->execute(['dob' => '1990-08-02', 'timezone' => 'America/Chicago']);
    print_r($response['data']);
} catch (ValidationException $e) {
    echo "Validation error: " . implode(', ', $e->getErrors());
} catch (APIException $e) {
    echo "API error: " . $e->getMessage();
    echo "Status code: " . $e->getStatusCode();
}
```

### Debug Mode

```php
// Enable debug logging
$client = new Client(
    apiKey: 'YOUR_API_KEY',
    debug: true
);
```

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "dob": "1990-01-01",
    "age_breakdown": {
      "years": 36,
      "months": 443,
      "weeks": 1927,
      "days": 13491,
      "hours": 323798,
      "minutes": 19427930,
      "seconds": 1165675811,
      "exact": {
        "years": 36,
        "months": 11,
        "days": 8,
        "text": "36 years, 11 months, 8 days"
      }
    },
    "age_words": {
      "years": "thirty-six",
      "ordinal": "thirty-sixth",
      "full": "thirty-six years old",
      "locale": "en-US"
    },
    "timezone": "America/Chicago",
    "locale": "en-US",
    "next_birthday": {
      "months": 0,
      "weeks": 3,
      "days": 22,
      "hours": 537,
      "minutes": 32229,
      "seconds": 1933788
    },
    "insights": {
      "generation": "Millennial",
      "zodiacSign": "Capricorn",
      "chineseZodiac": "Snake",
      "birthstone": "Garnet",
      "dayOfWeekBorn": "Monday",
      "isLeapYearBirth": false,
      "milestones": {
        "canVoteUS": true,
        "canDrinkUS": true,
        "canRentCarUS": true,
        "seniorDiscount": false
      }
    }
  }
}
```

## Requirements

- PHP 7.4 or higher
- Guzzle HTTP client

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/agecalculator?utm_source=packagist&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/agecalculator?utm_source=php&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/agecalculator?utm_source=php&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This package is available under the [MIT License](LICENSE).
