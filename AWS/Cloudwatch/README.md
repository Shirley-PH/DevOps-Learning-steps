# Amazon CloudWatch

Amazon CloudWatch is a monitoring service from AWS. It collects information
from AWS resources, such as EC2 instances, and displays it in graphs.

In this practice, we use CloudWatch to monitor CPU utilization and send an
email when the CPU usage is too high.

## Why is CloudWatch important?

An application can stop responding if a server is overloaded. Monitoring helps
us detect problems before users report them.

For example, CloudWatch can show whether an EC2 instance is using too much CPU.
If the CPU usage exceeds a limit that we define, CloudWatch can create an alarm
and send a notification by email.

This allows a team to:

- Detect server problems early.
- Investigate the application before it becomes unavailable.
- Record when an alarm starts and when it returns to normal.
- Receive a notification with Amazon Simple Notification Service (SNS).

## How does a CloudWatch alarm work?

An alarm compares metric data with a condition that we configure.

In this example:

- The resource is the EC2 instance called `web03`.
- The metric is **CPUUtilization**.
- The condition is CPU utilization greater than `10%`.
- The alarm is triggered when three data points inside three minutes are
  above `10%`.

The alarm has three main states:

| State | Meaning |
| --- | --- |
| **OK** | CPU utilization is below the configured limit. |
| **ALARM** | CPU utilization is above the configured limit. |
| **INSUFFICIENT_DATA** | CloudWatch does not have enough data to evaluate the alarm. |

After the alarm is triggered, CloudWatch can send a message to an SNS topic.
All email addresses subscribed to that topic receive the notification.

## Step 1: Launch an instance

First, create or launch an EC2 instance. In this practice, the instance is
named `web03`.

Open the EC2 console and select `web03`. Then open the **Monitoring** tab.

You can see CPU utilization and other monitoring information here.

![Monitoring graphic](monitoring-graphic.png)

By default, basic monitoring provides EC2 metrics every five minutes. Detailed
monitoring can provide metrics every minute, but this option can have an
additional cost. Check the AWS pricing for the selected region and account
before enabling it.

## Step 2: Install the stress tool

The `stress` tool creates artificial CPU and system load. We use it only to
test that the CloudWatch alarm works.

Install `stress` on Amazon Linux 2023:

```bash
sudo dnf install stress -y
```

This program shows the available options:

```text
Usage: stress [OPTION [ARG]] ...
 -?, --help         show this help statement
     --version      show version statement
 -v, --verbose      be verbose
 -q, --quiet        be quiet
 -n, --dry-run      show what would have been done
 -t, --timeout N    timeout after N seconds
     --backoff N    wait factor of N microseconds before work starts
 -c, --cpu N        spawn N workers spinning on sqrt()
 -i, --io N         spawn N workers spinning on sync()
 -m, --vm N         spawn N workers spinning on malloc()/free()
     --vm-bytes B   malloc B bytes per vm worker (default is 256MB)
     --vm-stride B  touch a byte every B bytes (default is 4096)
     --vm-hang N    sleep N secs before free (default none, 0 is inf)
     --vm-keep      redirty memory instead of freeing and reallocating
 -d, --hdd N        spawn N workers spinning on write()/unlink()
     --hdd-bytes B  write B bytes per hdd worker (default is 1GB)

Example: stress --cpu 8 --io 4 --vm 2 --vm-bytes 128M --timeout 10s
```

Create a script to generate CPU load for a few minutes:

```bash
#!/bin/bash

# Minimum target duration in seconds
MIN_DURATION=180

# Random sleep interval range between runs (in seconds)
MIN_SLEEP=1
MAX_SLEEP=4

if ! command -v stress >/dev/null 2>&1; then
    echo "Error: 'stress' is not installed."
    exit 1
fi

START_TIME=$SECONDS
ITERATION=1

echo "Starting CPU load test for CloudWatch alarm (>10% CPU) for at least ${MIN_DURATION}s..."

while true; do
    ELAPSED=$((SECONDS - START_TIME))
    if [ "$ELAPSED" -gt "$MIN_DURATION" ]; then
        break
    fi

    echo "[Iteration $ITERATION | Elapsed: ${ELAPSED}s] Running: stress -c 4 -t 5"
    stress -c 35 -t 65

    ELAPSED=$((SECONDS - START_TIME))
    if [ "$ELAPSED" -gt "$MIN_DURATION" ]; then
        break
    fi

    SLEEP_TIME=$((RANDOM % (MAX_SLEEP - MIN_SLEEP + 1) + MIN_SLEEP))
    echo "Sleeping for ${SLEEP_TIME}s..."
    sleep "$SLEEP_TIME"

    ITERATION=$((ITERATION + 1))
done

TOTAL_TIME=$((SECONDS - START_TIME))
echo "Finished. Total execution time: ${TOTAL_TIME}s."
```

Make sure the script is executable and run it:

```bash
chmod +x stress-test.sh
./stress-test.sh
```

Stop the test with `Ctrl+C` if necessary.

Do not run CPU stress tests in a production environment unless you have
permission and it is part of an approved maintenance plan.

## Step 3: Create a notification topic

CloudWatch needs an SNS topic to decide who should receive the alarm
notification.

1. Open the **CloudWatch** console.
2. Select **Alarms**, and then select **Create alarm**.
3. Select **Select metric**.
4. Select **EC2**.
5. Select **Per-Instance Metrics**.
6. Select the row for the `web03` instance and the **CPUUtilization** metric.
7. Select **Select metric**.

## Step 4: Configure the alarm condition

For the practice alarm:

- Select **Greater**.
- Enter `10` in the threshold field.
- Configure three consecutive periods of one minute.
- This means that three data points must be above `10%`.
- Enter a name, such as `Warning AWS/EC2 web03`.

If detailed monitoring is not enabled, basic monitoring sends a data point
every five minutes. In this case, wait longer or enable detailed monitoring
for a one-minute alarm.

## Step 5: Configure the SNS notification

1. In the **Notification** section, select **In alarm**.
2. Select **Create new topic**.
3. Enter a topic name.
4. Enter the email addresses that should receive the notification.
5. Select **Create topic**.
6. Review the alarm configuration.
7. Select **Create alarm**.

AWS sends a subscription confirmation email. Open the email and select
**Confirm subscription** for every recipient.

The recipient must confirm the subscription. Without confirmation, AWS cannot
send the alarm notification to that email address.

## Step 6: Test the alarm

Run the CPU load script on the EC2 instance:

```bash
./stress-test.sh
```

When the CPU utilization remains above `10%` for the required periods,
CloudWatch changes the alarm state from **OK** or
**INSUFFICIENT_DATA** to **ALARM**.

The alarm status is shown in CloudWatch:

![CloudWatch alarm](alarm.png)

When the CPU usage returns below the threshold, the alarm changes back to
**OK**. It is also possible to receive a second notification to show that the
alarm returned to normal.

The alarm graph shows the CPU utilization and the configured threshold:

![CPU utilization alarm graph](CPU-utilization-alarm-graph.png)

## Summary

CloudWatch collects metrics, SNS delivers notifications, and the alarm connects
both services. The alarm continuously evaluates the CPU utilization and creates
a notification when the value exceeds the configured condition.
