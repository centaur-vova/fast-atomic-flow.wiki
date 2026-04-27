> ⚠️ **Integration is not yet implemented**  
> This documentation is a draft. The endpoints described below do **not** exist yet.  
> Status: *planned for future releases after the stable release of the demo.*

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
```

### Configuration

Add to `config/services.php`:
```php
'fast_atomic_flow' => [
    'token' => env('FAST_ATOMIC_FLOW_TOKEN'),
],
```

And to `.env`:
```bash
FAST_ATOMIC_FLOW_TOKEN=your-token
```