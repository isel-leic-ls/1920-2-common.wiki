# Phase 3

## Introduction

This document describes the requirements for the third phase of the Software Laboratory project.

## Requirements

### HTTP Server

The main requirement for the third phase is the delivery of an HTTP server able to handle all the `GET` commands developed on the first and second phases.
This server must use the HTTP (Hypertext Transfer Protocol) protocol to receive command requests and return their responses.
The response's contents must use the `text/plain`,  and `text/html`.

### Additional commands ###

The application must support the additional commands: 

* The console application must also implement the additional `LISTEN /`, which starts the HTTP server. This command receives a `port` parameter containing the TCP port where the server should listen for requests.

### Hypermedia

The responses for any successful request must fulfil the following requirements:

* When the response is represented in the HTML format and contains a list, then each item must include a link to the item detail.
For instance, the HTML document returned on a successful `GET` to `/labels` must include links to each label, pointing to `/labels/{lid}`.

* The responses must also contain the links required to ensure the navigability between all the resources, as defined in the following graph.
For instance, the document returned on a successful `GET` to `/labels/{lid}` must contain a link to `/labels`.

* All the representations must include a link to the root (home) representation.

![Link graph](https://docs.google.com/drawings/d/e/2PACX-1vQPP1ygT2DvlhHxiN-l20HkIoPdHY1cN1BKqq0sizwYUE6O6R9PzmKU8s6_Bn1sO9-BDETUw-5RvP7j/pub?w=1367&h=812)
(Click [here](https://docs.google.com/drawings/d/e/2PACX-1vQPP1ygT2DvlhHxiN-l20HkIoPdHY1cN1BKqq0sizwYUE6O6R9PzmKU8s6_Bn1sO9-BDETUw-5RvP7j/pub?w=2051&h=1218) for a bigger picture)

**Note** - The document returned on a successful `GET` to `/rooms/search` should contain an HTML Form to collect the search parameters from the user.

## Delivery

This project phase must be delivery until May 23 (end of week 12), via the creation of a 0.3.0 tag on the GitHub repository.