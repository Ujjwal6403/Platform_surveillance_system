# Marvellous Platform Surveillance System

## Description

A Python-based system monitoring tool that periodically monitors
CPU, RAM, disk, network activity, and running processes and stores
the collected information in timestamp-based log files.

## Features

- CPU utilization monitoring
- RAM utilization monitoring
- Disk usage monitoring
- Network statistics monitoring
- Running process monitoring
- Process CPU and memory monitoring
- Timestamp-based log generation
- Periodic execution using schedule
- Command-line interface

## Tech Stack

- Python
- psutil
- schedule
- OS Module
- Command Line Arguments

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt

python PlatformSurveillance.py 1 Marvellous

## Sample Output

The system generates timestamp-based log files containing
CPU, RAM, disk, network, and process information.

See the sample log:

`SampleOutput