## Introduction

Welcome to the Inferno Test Kit tutorial!  This is a walkthrough of useful functionality provided by the Inferno
Framework to help test writers develop and package Inferno Test Suites, which can be used to evaluate conformance of
FHIR systems to applicable FHIR Implementation Guides or other criteria.

This tutorial is designed to demonstrate commonly used capabilities by the Inferno Framework step-by-step, with
the goal of providing a writing a basic set of tests for servers of the [US Core Implementation Guide v3.1.1](http://hl7.org/fhir/us/core/STU3.1.1/). You can either start at the beginning and work through each step, or skip to the steps you are interested in. Each step includes an independent `branch` in the [inferno-tutorial GitHub repository](https://github.com/inferno-training/inferno-tutorial) for easy navigation.

For general documentation about using Inferno Framework to create your own tests, visit the [Inferno Framework documentation](https://inferno-framework.github.io/inferno-core/).

## Environment setup

### GitHub Codespaces for HL7 DevDays "Let's Build" session

If you are attending the in-person Let's Build session at FHIR DevDays, you can receive temporary access to [GitHub Codespaces](https://github.com/features/codespaces) for the [inferno-tutorial](https://github.com/inferno-training/inferno-tutorial/) GitHub repository, which serves as an easy way to provision a cloud VM configured to run Inferno and support test development.

[Instructions to set up GitHub CodeSpaces](https://docs.google.com/document/d/1nhD782YsZtJpOmsNUJ5OQv6j9TZBeS7DyOdDSZJJIDw/edit?usp=sharing).

1. Run `./setup.sh` in the template repository to retrieve the necessary docker images and create a database.
2. Build your tests in the `lib` folder (see **Tutorial Steps** section below).
3. Run `run.sh` to compile your tests and run Inferno.

### Local installation

To develop tests for Inferno locally on your machine, perform the following steps to setup Inferno locally:

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Clone the [inferno-template](https://github.com/inferno-framework/inferno-template) repository. You can either clone this repository directly or click the green “Use this template” button to create your own repository based on this one.
3. Run `./setup.sh` in the template repository to retrieve the necessary docker images and create a database.
4. Build your tests in the `lib` folder.
5. Run `run.sh` to build your tests and run inferno.
6. Additional information can be found in the "Instructions" section of the [inferno-template README.md file](https://github.com/inferno-framework/inferno-template#readme).

## Tutorial Steps

The tutorial is broken into the following steps, which build on one-another. Each step has an associated `branch` in this repository; for example `step-2` and `step-2-solution`.

1. [Add `bearer_token` user input](https://github.com/inferno-training/inferno-tutorial/wiki/1.-Accepting-User-Bearer-Token-Input)
2. [Create a new search test](https://github.com/inferno-training/inferno-tutorial/wiki/2.-Create-a-new-search-test)
3. [Add implementation guide package](https://github.com/inferno-training/inferno-tutorial/wiki/3.-Add-Implementation-Guide-Package)
4. [Using Ruby to automate repetitive tests](/inferno-training/inferno-tutorial/wiki/4.-Using-Ruby-to-automate-repetitive-tests)
5. [Messages and Result Status](/inferno-training/inferno-tutorial/wiki/5.-Messages-and-Result-Status)
6. [Importing tests](/inferno-training/inferno-tutorial/wiki/6.-Importing-Tests)

By the end of the tutorial, you will have a working set of `patient` search tests for all relevant US Core resources, integrated with optional SMART App Launch tests imported from another test kit:

<img width="1338" alt="Screen Shot 2022-06-09 at 1 41 43 AM" src="https://user-images.githubusercontent.com/412901/172773738-e9a30a2a-2a40-4af6-8d47-f2acd1f28bfd.png">

## Resources

### Reference servers to test against
Since we are writing tests for servers, it is helpful to have reference servers to develop tests against.  Some
commonly used reference servers, loaded with data, include:

* **Inferno Standardized API Demonstration Server**: https://inferno.healthit.gov/reference-server/r4.  This server is protected by a simple mock OAuth2.0 implementation, which can be bypassed by using `SAMPLE_TOKEN` bearer token.  Use patient `85` or `355`.
* **HAPI Public Server**: https://hapi.fhir.org/r4

Additional public test servers are listed on the HL7 Confluence [Public Test Servers](https://confluence.hl7.org/display/FHIR/Public+Test+Servers) Page