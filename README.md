# Giwa's GZIP Converter

![Gzip](https://github.com/user-attachments/assets/4943fd8c-aedd-4a24-8530-f138bf20f6d0)

Automatically compress your HTTP request bodies with GZIP encoding in Burp Suite.

## What Does It Do?

This Burp Suite extension automatically compresses HTTP request bodies using GZIP compression. It intercepts outgoing requests, compresses the body content, and updates the headers appropriately in real-time.

Perfect for penetration testing, security research, performance testing, and API testing where you need to simulate compressed traffic or test how applications handle compressed requests.

## Key Features

Real-time compression that works automatically as requests pass through Burp. You can filter which HTTP methods and content types get compressed, track compression statistics, monitor activity with detailed logs, configure compression levels from 1-9, and use regex URL filters.

The extension comes with a clean tabbed interface that's easy to navigate and configure.

## What Gets Compressed

The extension handles POST, PUT, PATCH, and DELETE requests. For content types, it supports application/json, application/xml, application/x-www-form-urlencoded, and all text types. You can also enable compression for all content types if needed.

## Quick Start

Open Burp Suite and go to Extensions then Installed. Click Add and select this Python file. The extension loads automatically.

Once loaded, enable the extension from the "GZip Compressor" tab, configure your settings for methods and content types, set URL filters using regex if needed, then monitor the activity and statistics in real-time.

## Configuration Options

Compression Level: Set strength from 1-9 (default is 6)
URL Filter: Use regex patterns to target specific URLs (default catches everything)  
HTTP Methods: Choose which methods to compress (POST, PUT, PATCH are default)
Content Types: Select which content types to compress (JSON, XML, Form, Text are default)

## Interface

The extension has three main sections:

Configuration tab for enabling compression, adjusting settings, and configuring filters.

Activity Monitor showing real-time compressed requests with original vs compressed sizes, compression ratios, and success status.

Statistics tab displaying total requests processed, successful compressions, bytes saved, error counts, and success rates.

## Why Use This Extension?

Simple setup with no complex configuration needed. The extension handles technical details automatically while giving you smart filtering that only compresses what makes sense. 

You get performance tracking to see compression ratios and bytes saved. Debug-friendly logging helps troubleshoot issues. The extension is lightweight with minimal impact on Burp Suite performance.

## Important Notes

The extension automatically adds Content-Encoding: gzip headers and updates Content-Length headers. It skips requests that are already compressed and only processes requests with actual body content.

## Troubleshooting

If the extension isn't compressing requests, check that compression is enabled, verify your URL filter matches the target, make sure the HTTP method is selected, and check content type settings.

For compression errors, check the debug log for details, try reducing the compression level, or reset statistics and try again.

Made by Giwa for the security testing community.
