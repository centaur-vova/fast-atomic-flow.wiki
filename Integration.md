# Integration

## Laravel

### Via HTTP Client

```php
use Illuminate\Support\Facades\Http;

Http::withToken(config('services.fast_atomic_flow.token'))
    ->post('https://fast.af.l3373.xyz/api/task/status', [
        'id' => $job->getJobId(),
        'status' => 'processing',
        'mc' => 4,
        'progress' => 0,
        'worker' => null,
        'message' => 'Job started',
        'meta' => [
            'job_class' => get_class($job),
            'attempt' => $job->attempts(),
        ],
    ]);