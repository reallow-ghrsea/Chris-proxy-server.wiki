## Testing on Proxy with Relic and Artillery

YML File for Tests: 

> config:
>  target: "http://localhost:9000"
>  phases:
>    - duration: 60
>      arrivalRate: 10
> http: 
>   pool: 10
> scenarios:
>     - flow:
>         - loop:
>             - get:
>                 url: "/1000"
>           count: 100


## New Relic Dashboard Results: 
https://drive.google.com/file/d/1Rz_vq49aUWaNwWNXFOhflFk0I-VuSPjB/view?usp=sharing


## Artillery Prelim Results: 

Elapsed time: 10 seconds
  Scenarios launched:  100
  Scenarios completed: 0
  Requests completed:  5624
  RPS sent: 571.49
  Request latency:
    min: 1.9
    max: 250.9
    median: 38.8
    p95: 77.1
    p99: 122.2
  Codes:
    200: 2789
    301: 2835

Warning: 
CPU usage of Artillery seems to be very high (pids: 29483)
which may severely affect its performance.
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:06:01(-0700) 2019-04-29
Elapsed time: 21 seconds
  Scenarios launched:  83
  Scenarios completed: 6
  Requests completed:  5983
  RPS sent: 602.09
  Request latency:
    min: 4.1
    max: 818.1
    median: 90.7
    p95: 240.9
    p99: 395
  Codes:
    200: 2971
    301: 3012

Report @ 19:06:11(-0700) 2019-04-29
Elapsed time: 31 seconds
  Scenarios launched:  54
  Scenarios completed: 4
  Requests completed:  5440
  RPS sent: 550.3
  Request latency:
    min: 4.5
    max: 1143.6
    median: 146.2
    p95: 378.6
    p99: 470.8
  Codes:
    200: 2716
    301: 2724

Warning: High CPU usage warning (pids: 29483).
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:06:21(-0700) 2019-04-29
Elapsed time: 41 seconds
  Scenarios launched:  61
  Scenarios completed: 10
  Requests completed:  7113
  RPS sent: 722.03
  Request latency:
    min: 4
    max: 803.7
    median: 168.5
    p95: 299.8
    p99: 366.2
  Codes:
    200: 3551
    301: 3562

Report @ 19:06:31(-0700) 2019-04-29
Elapsed time: 51 seconds
  Scenarios launched:  34
  Scenarios completed: 6
  Requests completed:  4970
  RPS sent: 479.02
  Request latency:
    min: 8.3
    max: 1487.7
    median: 285.8
    p95: 539.9
    p99: 599.9
  Codes:
    200: 2479
    301: 2491

Warning: High CPU usage warning (pids: 29483).
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:06:42(-0700) 2019-04-29
Elapsed time: 1 minute, 1 second
  Scenarios launched:  49
  Scenarios completed: 13
  Requests completed:  7811
  RPS sent: 780.86
  Request latency:
    min: 4.6
    max: 949.7
    median: 222.2
    p95: 359.1
    p99: 455.2
  Codes:
    200: 3944
    301: 3867

Warning: High CPU usage warning (pids: 29483).
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:06:52(-0700) 2019-04-29
Elapsed time: 1 minute, 11 seconds
  Scenarios launched:  44
  Scenarios completed: 19
  Requests completed:  7734
  RPS sent: 780.73
  Request latency:
    min: 5.9
    max: 885.4
    median: 235.1
    p95: 324.8
    p99: 361.1
  Codes:
    200: 3866
    301: 3868

Warning: High CPU usage warning (pids: 29483).
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:07:02(-0700) 2019-04-29
Elapsed time: 1 minute, 21 seconds
  Scenarios launched:  38
  Scenarios completed: 21
  Requests completed:  7027
  RPS sent: 732.05
  Request latency:
    min: 5.9
    max: 1179.9
    median: 268.9
    p95: 437.9
    p99: 557.8
  Codes:
    200: 3396
    301: 3631

Report @ 19:07:12(-0700) 2019-04-29
Elapsed time: 1 minute, 31 seconds
  Scenarios launched:  39
  Scenarios completed: 24
  Requests completed:  7619
  RPS sent: 756.62
  Request latency:
    min: 3.5
    max: 1327.2
    median: 282.8
    p95: 435.1
    p99: 773.4
  Codes:
    200: 3870
    301: 3749

Warning: High CPU usage warning (pids: 29483).
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:07:22(-0700) 2019-04-29
Elapsed time: 1 minute, 42 seconds
  Scenarios launched:  35
  Scenarios completed: 28
  Requests completed:  6857
  RPS sent: 701.33
  Request latency:
    min: 3.6
    max: 1217.4
    median: 281.2
    p95: 514.5
    p99: 611.6
  Codes:
    200: 3379
    301: 3478

Report @ 19:07:33(-0700) 2019-04-29
Elapsed time: 1 minute, 52 seconds
  Scenarios launched:  24
  Scenarios completed: 23
  Requests completed:  4920
  RPS sent: 460.83
  Request latency:
    min: 5.9
    max: 1979.3
    median: 345.9
    p95: 666.2
    p99: 787.6
  Codes:
    200: 2479
    301: 2441

Report @ 19:07:43(-0700) 2019-04-29
Elapsed time: 2 minutes, 2 seconds
  Scenarios launched:  21
  Scenarios completed: 26
  Requests completed:  4351
  RPS sent: 435.6
  Request latency:
    min: 6.9
    max: 1977
    median: 417.6
    p95: 759.9
    p99: 905.3
  Codes:
    200: 2220
    301: 2131

Report @ 19:07:53(-0700) 2019-04-29
Elapsed time: 2 minutes, 12 seconds
  Scenarios launched:  18
  Scenarios completed: 23
  Requests completed:  4721
  RPS sent: 480.45
  Request latency:
    min: 6.7
    max: 2003
    median: 362
    p95: 783.4
    p99: 941.1
  Codes:
    200: 2307
    301: 2414

Warning: High CPU usage warning (pids: 29483).
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:08:03(-0700) 2019-04-29
Elapsed time: 2 minutes, 23 seconds
  Scenarios launched:  0
  Scenarios completed: 37
  Requests completed:  7186
  RPS sent: 702.06
  Request latency:
    min: 6.6
    max: 971.6
    median: 249.8
    p95: 431.3
    p99: 485.5
  Codes:
    200: 3639
    301: 3547

Warning: High CPU usage warning (pids: 29483).
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:08:13(-0700) 2019-04-29
Elapsed time: 2 minutes, 33 seconds
  Scenarios launched:  0
  Scenarios completed: 36
  Requests completed:  6536
  RPS sent: 662.89
  Request latency:
    min: 5.5
    max: 547.6
    median: 242.1
    p95: 413.7
    p99: 535.1
  Codes:
    200: 3220
    301: 3316

Warning: High CPU usage warning (pids: 29483).
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:08:23(-0700) 2019-04-29
Elapsed time: 2 minutes, 43 seconds
  Scenarios launched:  0
  Scenarios completed: 45
  Requests completed:  6630
  RPS sent: 659.34
  Request latency:
    min: 6
    max: 589.9
    median: 236.6
    p95: 434.7
    p99: 535.4
  Codes:
    200: 3312
    301: 3318

Report @ 19:08:33(-0700) 2019-04-29
Elapsed time: 2 minutes, 53 seconds
  Scenarios launched:  0
  Scenarios completed: 64
  Requests completed:  7835
  RPS sent: 772.51
  Request latency:
    min: 3.1
    max: 312.5
    median: 164
    p95: 241.4
    p99: 274.4
  Codes:
    200: 3984
    301: 3851

Report @ 19:08:43(-0700) 2019-04-29
Elapsed time: 3 minutes, 3 seconds
  Scenarios launched:  0
  Scenarios completed: 84
  Requests completed:  6844
  RPS sent: 686.86
  Request latency:
    min: 2.9
    max: 366
    median: 111.9
    p95: 206.3
    p99: 265.8
  Codes:
    200: 3440
    301: 3404

Warning: High CPU usage warning (pids: 29483).
See https://artillery.io/docs/faq/#high-cpu-warnings for details.

Report @ 19:08:50(-0700) 2019-04-29
Elapsed time: 3 minutes, 9 seconds
  Scenarios launched:  0
  Scenarios completed: 131
  Requests completed:  4799
  RPS sent: 772.7
  Request latency:
    min: 1
    max: 172.2
    median: 48.5
    p95: 116.5
    p99: 131.9
  Codes:
    200: 2438
    301: 2361

All virtual users finished
Summary report @ 19:08:50(-0700) 2019-04-29
  Scenarios launched:  600
  Scenarios completed: 600
  Requests completed:  120000
  RPS sent: 634.08
  Request latency:
    min: 1
    max: 2003
    median: 211.9
    p95: 474.5
    p99: 713.9
  Scenario counts:
    0: 600 (100%)
  Codes:
    200: 60000
    301: 60000
