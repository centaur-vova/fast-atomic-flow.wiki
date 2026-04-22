# Integration

## Laravel

### Install via Composer (soon)

### Manual setup

Add middleware or use HTTP client:

```php
use Illuminate\Support\Facades\Http;

Http::post('https://fast.af.l3373.xyz/api/task/status', [
    'headers' => [
        'Authorization' => 'Bearer ' . env('API_TOKEN'),
    ],
    'json' => [
        'id' => $job->jobId,
        'status' => 'processing',
        // ...
    ],
]);