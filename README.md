# Laravel OpenAI PHP Client

Laravel integration with the [openai-php/client](https://github.com/openai-php/client) SDK, making it easy to use OpenAI's GPT models in your Laravel applications.

## Features
- Seamless OpenAI PHP client integration in Laravel
- Configure API key via `.env`
- Use OpenAI completions, embeddings, and more in controllers/services

## Installation
```bash
composer require openai-php/laravel
```

Publish the config:
```bash
php artisan vendor:publish --tag=openai-config
```

Add your API key to `.env`:
```
OPENAI_API_KEY=sk-your-key-here
```

## Usage
```php
use OpenAI\Laravel\Facades\OpenAI;

$response = OpenAI::chat()->create([
    'model' => 'gpt-3.5-turbo',
    'messages' => [['role' => 'user', 'content' => 'Hello!']],
]);
```

## Requirements
- PHP 8.1+
- Laravel 9+
- OpenAI API key

## License
MIT