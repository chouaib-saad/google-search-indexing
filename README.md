# Google Search Indexing API

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![PHP Version](https://img.shields.io/badge/PHP-%3E%3D7.4-blue.svg)](https://www.php.net/)
[![Build Status](https://github.com/chouaib-saad/google-search-indexing/workflows/build/badge.svg)](https://github.com/chouaib-saad/google-search-indexing/actions)

A robust PHP wrapper for the Google Search Indexing API that enables developers to programmatically submit URLs for indexing and manage search indexing status directly through Google's official API.

## 🎯 Vision

This project aims to simplify integration with Google's Search Indexing API by providing a clean, easy-to-use PHP interface. By abstracting the complexity of API authentication and request handling, developers can focus on managing their website's indexing status without worrying about low-level implementation details.

## 🚀 Features

- **📱 Simple Integration** - Easy-to-use PHP interface for the Google Search Indexing API
- **🔄 Batch Operations** - Submit multiple URLs for indexing or deletion in a single operation
- **🔐 Secure Authentication** - Support for Google Cloud service accounts with proper credential management
- **✅ Request Validation** - Built-in validation for URLs and API parameters
- **📊 Response Handling** - Clear, structured response objects for API requests
- **⚡ Performance Optimized** - Efficient request batching and connection pooling
- **📝 Comprehensive Logging** - Detailed logging for debugging and monitoring
- **🧪 Well Tested** - Comprehensive test suite covering all major functionality

## 🛠 Tech Stack

- **Language**: PHP (>=7.4)
- **HTTP Client**: cURL/Guzzle
- **Authentication**: Google Cloud Service Account
- **API**: Google Search Indexing API v3
- **Package Manager**: Composer
- **Testing**: PHPUnit

## 📦 Installation

### Using Composer

The recommended way to install this package is via Composer:

```sh
composer require chouaib-saad/google-search-indexing
```

### Manual Installation

Download the release and extract it to your project directory, then follow the setup instructions below.

## 🔧 Setup & Configuration

### 1. Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable the "Google Search Console API"

### 2. Create a Service Account

1. Navigate to "APIs & Services" → "Credentials"
2. Click "Create Credentials" → "Service Account"
3. Fill in the service account details
4. Create a JSON key for the service account
5. Download the JSON key file

### 3. Add Service Account to Search Console

1. Go to [Google Search Console](https://search.google.com/search-console)
2. Verify your property
3. Add the service account email as a verified owner

### 4. Configure Your Application

Add the JSON key file to your project and configure the library:

```php
require_once 'vendor/autoload.php';

use GoogleSearchIndexing\IndexingAPI;

$config = [
    'credentials_file' => '/path/to/service-account-key.json',
    'url' => 'https://www.your-website.com',
];

$indexing = new IndexingAPI($config);
```

## 📚 Usage Examples

### Submit a Single URL for Indexing

```php
$result = $indexing->indexUrl('https://www.example.com/page');

if ($result['success']) {
    echo "URL indexed successfully!";
} else {
    echo "Error: " . $result['error'];
}
```

### Request URL Removal from Index

```php
$result = $indexing->removeUrl('https://www.example.com/old-page');

if ($result['success']) {
    echo "URL removal requested!";
} else {
    echo "Error: " . $result['error'];
}
```

### Batch Submit Multiple URLs

```php
$urls = [
    'https://www.example.com/page1',
    'https://www.example.com/page2',
    'https://www.example.com/page3',
];

$results = $indexing->batchIndex($urls);

foreach ($results as $url => $result) {
    if ($result['success']) {
        echo "$url indexed successfully\n";
    } else {
        echo "$url failed: " . $result['error'] . "\n";
    }
}
```

### Batch Remove Multiple URLs

```php
$urls = [
    'https://www.example.com/old-page1',
    'https://www.example.com/old-page2',
];

$results = $indexing->batchRemove($urls);

foreach ($results as $url => $result) {
    if ($result['success']) {
        echo "$url removal requested\n";
    } else {
        echo "$url failed: " . $result['error'] . "\n";
    }
}
```

### Check URL Indexing Status

```php
try {
    $status = $indexing->getUrlStatus('https://www.example.com/page');
    
    echo "Last Crawl: " . $status['lastCrawlTime'] . "\n";
    echo "Indexed: " . ($status['indexingAllowed'] ? 'Yes' : 'No') . "\n";
} catch (Exception $e) {
    echo "Error: " . $e->getMessage();
}
```

## 🔐 API Reference

### `__construct(array $config)`
Initialize the IndexingAPI with configuration.

**Parameters:**
- `credentials_file` (string): Path to Google Cloud service account JSON key
- `url` (string): Your website base URL

### `indexUrl(string $url)`
Submit a single URL for indexing.

**Returns:** Array with `success` (bool) and optional `error` (string)

### `removeUrl(string $url)`
Request removal of a URL from search index.

**Returns:** Array with `success` (bool) and optional `error` (string)

### `batchIndex(array $urls)`
Submit multiple URLs for indexing in batch.

**Returns:** Associative array with URLs as keys and results as values

### `batchRemove(array $urls)`
Request removal of multiple URLs in batch.

**Returns:** Associative array with URLs as keys and results as values

### `getUrlStatus(string $url)`
Get the current indexing status of a URL.

**Returns:** Array with indexing status information

## ✅ Requirements

- PHP >= 7.4
- cURL extension enabled
- Composer (recommended)
- Google Cloud Service Account

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. To contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 Testing

Run the test suite:

```bash
composer test
```

Or with PHPUnit directly:

```bash
./vendor/bin/phpunit tests/
```

## 🐛 Troubleshooting

### Authentication Errors
- Verify the service account JSON file path is correct
- Ensure the service account has proper permissions
- Check that the service account email is added to Google Search Console

### Invalid URL Errors
- Ensure URLs are properly formatted with http:// or https://
- Verify the URL belongs to your verified Search Console property

### Rate Limiting
- The API has rate limits. Implement exponential backoff for retries
- Consider batching requests for better performance

## 📄 License

Licensed under the [MIT License](LICENSE)

## 🙏 Acknowledgments

- Google for the Search Indexing API
- PHP community for excellent tools and libraries
- Contributors who help improve this project

## 👨‍💻 About the Author

**chouaib-saad** is a passionate full-stack developer specializing in PHP, SEO automation, and cloud integration. This project represents a commitment to making Google Search API integration accessible and straightforward for all PHP developers.

### Connect with me:
- 💼 **Portfolio**: https://chouaib-saad.vercel.app/
- 📧 **Email**: choiyebsaad2000@gmail.com
- 🐙 **GitHub**: https://github.com/chouaib-saad
- 📱 **Support**: Available for questions via GitHub Issues

---

**Copyright © 2025 chouaib-saad. All rights reserved.**
