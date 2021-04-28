Welcome to the ko_ug_draft wiki!
[TOC]



# Kontain User Guide


## About This Document {#about-this-document}

This document provides information for developers to install Kontain and experiment with running workloads based on sample program code (available in the Kontain release repository) or using their own applications. 

Reference Kontain release: v0.1-beta2


## Introduction to Kontain {#introduction-to-kontain}

Kontain is the way to run container workloads "Secure, Fast and Small - choose three". Kontain runs a workload as a unikernel, directly on the hardware layer, in its own, dedicated Kontain Virtual Machine (one VM per process). 

A workload can be an unmodified Linux executable running as a unikernel or a unikernel created from source code relinked with Kontain libraries. _No source code modification is needed to create a Kontain unikernel. _

Running a workload as a unikernel in a Kontain Virtual Machine provides VM-level isolation and security, _with none of the traditional VM overhead_. There is no OS layer in the VM. Startup time for a Kontain workload is actually closer to that of a Linux process and faster than startup for a Docker container.

A Kontain VM is optimized to provide the workload with just the features it needs (CPU and memory) to execute. The VM interacts with the outside world via a limited set of hypercalls to the Kontain Virtual Machine Monitor (KM). 

By virtue of its small size and limited functionality, a Kontain VM provides a secure environment for the application running inside. As an example, workloads running in a Kontain VM would have been immune to the Meltdown security flaw, even on unpatched kernels and CPUs.


### Compatible with Existing Container Workflows {#compatible-with-existing-container-workflows}

Kontain seamlessly plugs into Docker and Kubernetes runtime environments.

Kontain’s OCI-compliant image spec and runtime code ensure command-line and API compatibility with existing tools in your container workflow.

Kontain requires little or no change to existing CI/CD systems, orchestration configurations, and monitoring systems. 


### Linux Platform Portability {#linux-platform-portability}

Kontain runs on Linux hosts that meet these minimum requirements:  

*   CPU: Intel or AMD  
*   Linux kernel: Version 4.15 or higher
*   Distribution: Ubuntu 20 and Fedora 32 (or newer) are recommended
*   Hardware virtualization enabled, using either: 
    *   KVM installed and enabled (requires stock kernel module version on Linux kernel 5.0 or higher), or
    *   Kontain Kernel Module (KKM) (included in the Kontain release) 


### Kontain in the Cloud {#kontain-in-the-cloud}

Kontain runs on a Linux VM with either KVM enabled or KKM installed. 

Kontain runs on Azure, Google Cloud, and AWS instances supporting “nested virtualization”, i.e. with KVM enabled. Check with your cloud provider regarding nested virtualization support and configuration requirements. 

On AWS, only “metal” instances (e.g. i3.metal) can support nested virtualization. For user convenience, Kontain provides an AWS Ubuntu-based AMI pre-configured with Kontain, Docker, and KKM. See “[[Using a Kontain AMI on AWS|https://github.com/kreative-kat/ko_ug_draft/wiki/Home/_edit#using-a-kontain-ami-on-aws-using-a-kontain-ami-on-aws]].” 


### Do I Need KVM or KKM? {#do-i-need-kvm-or-kkm}

On Linux development machines, Kontain can run on the machine directly, with either KVM (native Linux virtualization) or KKM (Kontain kernel module) installed.

On OSX and Windows development machines, Kontain can be run in a Linux VM with either KVM module (nested virtualization) enabled or the KKM module installed. Support for nested virtualization depends on the hypervisor. KKM can be installed in the Linux VM if the hypervisor does not support nested virtualization.

Certain hypervisors and cloud providers do not support nested virtualization on a VM, or support it only on VMs that fall within a specific size or price range. Where KVM virtualization is unavailable, a VM with the Kontain kernel module (KKM) installed is needed to run Kontain. 

In short, KKM enables nested virtualization wherever you can install a kernel module. And KKM can co-exist with KVM if both are installed on the same box. 


## Kontain Basics {#kontain-basics}

Kontain provides a mechanism to create a unikernel from unmodified application source code and execute the unikernel in a dedicated VM. Kontain provides VM-level isolation guarantees for security with very low overhead compared to regular Linux processes. For example, workloads run under Kontain would have been immune to Meltdown security breach, even on unpatched kernels and CPUs.

Kontain consists of two components: Virtual Machine runtime and tools to build unikernels. Together, they provide VM-based sandboxing to run workloads.

The Kontain Virtual Machine Monitor (KM) is a user-space application that initializes Kontain VM facilities, loads the unikernel image into VM memory, and runs the workload inside the VM_._ KM manages requests from the application as it runs.

Kontain VMs interact with the outside world via a limited set of hypercalls to the Kontain Virtual Machine Monitor (KM). This dedicated VM is ephemeral; it exists only to support one instance of an application.

A Kontain VM is optimized to provide the workload with just the features it needs to execute--mainly CPU and memory.  The Kontain VM model dynamically adjusts to application requirements, for example, growing and shrinking memory to meet the application’s demands and adding and removing vCPU as the application manipulates thread pools. KM spawns additional KM processes as needed to manage dedicated VMs.

A Kontain unikernel is the application code packaged with the Kontain runtime library. At runtime, this small, executable artifact runs in a Kontain VM. 

A Kontain unikernel can be created from any application, containerized or not:  

*   In many cases, Kontain can run unmodified Linux binaries as a unikernel (e.g., statically linked GO programs and applications linked for Alpine Linux). 
*   Some application code may need to be re-linked with a Kontain runtime library so it can be run as a unikernel. 
*   To learn more about unikernel creation, see &lt;LINK>

Kontain runtime libraries: A Kontain runtime library provides all of the system call interfaces that are called from the application, with no unnecessary overhead. It provides a runtime environment for one instance of the application. 

Krun (Kontain runtime) is an [OCI](https://opencontainers.org/) runtime used to build and run an application as a Kontain unikernel in a nested VM.  

*   Krun can be invoked from Docker, Podman, and other container management tools. 
*   Krun can also be used to run kontainers directly.


### 


### How Kontain Works with Docker* {#how-kontain-works-with-docker*}

*NOTE: Although this section refers to using Kontain with Docker, Kontain works equally well with other container management tools, e.g. RedHat Podman. 

You can use Docker to build and run a Kontain workload, as a unikernel, in a ‘kontainer.’ 

A ‘kontainer’ is a Docker (OCI) container with a unikernel in the kontainer image, and Kontain runtime (krun) available at runtime. As in a regular Docker workflow, a kontainer image is created using the `docker build` command. The standard executable in the container image is replaced with a Kontain unikernel. 

A kontainer is run by passing Kontain runtime (krun) to `docker run.` 

To run a kontainer, Docker must be configured to use krun. See [Runtime Config for Docker](#runtime-config-for-docker) for instructions.

You can also run a Kontain workload as a Docker container with default Docker runtime. This use model still provides the benefits of running a workload as a unikernel in a VM, but Docker overhead is still present. More importantly, `docker exec` and any subprocesses present will evade wrapping in a VM; instead, these will be executed outside of Kontain. Therefore, while this method can be useful for testing, it should not be used in production. 

For more information, see [Using Docker Runtime](#using-docker-runtime).


## Contents {#contents}

[Quick Start ](#quick-start)



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Using Kontain with Your Application"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Using Kontain with Your Application](#heading=h.mtnjjzeilauy)



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Debugging Kontain Workloads"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Debugging Kontain Workloads](#heading=h.9wnvx7hzduf4)

[Appendix](#topics)



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Known Issues and Limitations"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Known Issues and Limitations](#heading=h.sycbqy2j4ioc)



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "FAQs"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[FAQs](#heading=h.arbn3tk9fsl)


### Additional Documentation and Support {#additional-documentation-and-support}



*   Command line help: `/opt/kontain/bin/km --help`
*   [Debugging Kontain Unikernels](https://www.google.com/url?q=https://docs.google.com/document/d/17s0QY73C_x1LEOXzkTl9MPKrNGo7PSaD-f9oZ8phkkI/edit?usp%3Dsharing&sa=D&source=editors&ust=1619070677677000&usg=AOvVaw3wDZDS-8ACFqu6ioKfKDj-)_ _


## Quick Start {#quick-start}

What’s in this section: 



*   Getting Started: Install a preconfigured Kontain box on your laptop or desktop. 
*   Tutorial #1: Try Kontain using a ‘Hello World’ example C program.
    *   Part A: Create a unikernel from a simple C program and run it in a Kontain VM.
    *   Part B: Package a unikernel as a kontainer, pass to Docker, and run with Kontain runtime (krun).
*   Tutorial #2: Package Kontain Java with a sample Java application into a kontainer and run as a Docker container. 


## Getting Started: Using Kontain’s Pre-Configured Linux VM {#getting-started-using-kontain’s-pre-configured-linux-vm}

For a quick and easy way to start exploring Kontain, we recommend that you run the prepared Ubuntu VM available from Vagrant Cloud. The Vagrant VM brings fully functional Kontain onto your desktop or laptop and provides a stable platform for exploration and validation: 



*   Ubuntu 20.10 
*   Kontain pre-installed 
*   KKM (Kontain kernel module) supports nested virtualization
*   Docker is installed and configured for use with Kontain
*   Compatible with Windows, Linux, and Mac OS

Prerequisite: Both [vagrant](https://www.vagrantup.com/) and [virtualbox](https://www.virtualbox.org/) must be installed on your host machine. 



1. Create a local directory and cd to it: 

    ```
    mkdir try-kontain; cd try-kontain
    ```


2. Run `kontain/beta2-kkm` from Vagrant Cloud:

    ```
    vagrant init kontain/beta2-kkm
    vagrant up --provider=virtualbox
    vagrant ssh
    ```


3. Reference: [https://app.vagrantup.com/kontain/boxes/beta2-kkm](https://app.vagrantup.com/kontain/boxes/beta2-kkm)


### What’s Next?  {#what’s-next}

To try Kontain with compiled code, go to [Tutorial #1, Part A: Create and Run a Unikernel|https://github.com/kreative-kat/ko_ug_draft/wiki/_new#tutorial-1-part-a-create-and-run-a-unikernel-tutorial-1-part-a-create-and-run-a-unikernel]` `

To try Kontain with an interpreted language application, go to 

<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Tutorial #2: Build and Run a Java Kontainer"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Tutorial #2: Build and Run a Java Kontainer](#heading=h.53meyzn0z24j)

To try Kontain with your own application code, go to 

<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Using Kontain with Your Application"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Using Kontain with Your Application](#heading=h.fopnwsnhkgpx) 


## Tutorial #1, Part A: Create and Run a Unikernel {#tutorial-#1-part-a-create-and-run-a-unikernel}

In this first tutorial, you’ll create a Kontain unikernel from a simple program written in C, then validate the result by running the unikernel in Kontain Monitor (KM). 

You will be running Kontain Monitor from the command line. For KM command line help, go to:  `/opt/kontain/bin/km --help`


### Setup {#setup}



*   Assumes pre-configured Kontain Vagrant box (or Kontain installed with access to /dev/kvm or /dev/kkm) See [”Getting Started: Using Kontain’s Pre-Configured Linux VM”](#getting-started-using-kontain’s-pre-configured-linux-vm)  
*   Requires gcc and kontain-gcc to be installed.

NOTE: The C program used here is provided in the km-releases/examples directory.


### Procedure  {#procedure}



1. Create a new directory and write a simple ‘Hello World’ program:


```
dir=$(mktemp -d)
file=kontain-example
cat <<EOF > $dir/$file.c
#include <stdio.h>
#include <sys/utsname.h>
int main(int argc, char* argv[])
{
   struct utsname name;
   printf("Hello World from the following runtime environment: \n");
   if (uname(&name) >= 0) {
      printf("sysname \t= %s\nnodename \t= %s\nrelease \t= %s\nversion \t= %s\nmachine \t= %s\n",
             name.sysname,
             name.nodename,
             name.release,
             name.version,
             name.machine);
   }
   return 0;
}
EOF

```



2. Compile the code (without linking) using gcc: 

 `gcc -c -o $dir/$file.o $dir/$file.c`



3. Link with object files with the Kontain runtime library to create a Kontain unikernel. Use Kontain’s gcc wrapper for the linking operation:


```
/opt/kontain/bin/kontain-gcc -o $dir/$file.km $dir/$file.o
```


Note that `.km` is the ELF file with the Kontain unikernel. 



4. Run the application as a unikernel in a Kontain VM:


```
/opt/kontain/bin/km $dir/$file.km
```



## Tutorial #1, Part B: Build and Run a Kontainer with Docker  {#tutorial-#1-part-b-build-and-run-a-kontainer-with-docker}

In this example, you’ll build a Docker container with a Kontain unikernel (kontainer), then run the workload with Kontain Monitor (KM). 


### Setup {#setup}



*   Assumes the files created in Tutorial #1, Part A are available; the same `file` and `dir` vars are used here. 
*   Assumes pre-configured Kontain Vagrant box (or Kontain installed with access to /dev/kvm or /dev/kkm and Docker configured) 


### Procedure  {#procedure}



1. Write a Dockerfile to build a Kontain image (kontainer) that includes your unikernel.


```
cat <<EOF | docker build -t kontain-hello $dir -f -
FROM scratch
COPY $file.km /
ENTRYPOINT [ "/opt/kontain/bin/km"]
CMD [ "/$file.km" ]
EOF

```



2. Use `docker run` to run the workload with Kontain Monitor (KM):


```
docker run --rm --runtime=krun kontain-hello
```



### What’s Next?  {#what’s-next}

If you want to experiment with Kontain using your own compiled language application, see “[Using Kontain with Your Application](#using-kontain-with-your-application).” 


## 


## Tutorial #2: Build and Run a Java Kontainer {#tutorial-#2-build-and-run-a-java-kontainer}

In this demo, you’ll use Docker to build and package Java application files with the Kontain Java runtime environment, then run the workload as a unikernel using Docker run with the `--runtime krun` flag. Kontain runtime provides access to the virtualization device and to pre-installed libraries.

<span style="text-decoration:underline;">NOTES</span>:



*   The application source is the <code>[gs-rest-service Spring Guides repo](https://github.com/spring-guides/gs-rest-service.git)</code> from Spring Boot. 
*   Any Java base image would work, but for this demo, we’re using <code>adoptopenjdk/openjdk11:alpine</code> and <code>adoptopenjdk/openjdk11:alpine-jre</code> 
*   For the Kontain Jave image, we’re using the pre-built Kontain Java unikernel available from Docker Hub. 


### Setup {#setup}



*   Assumes Vagrant box with Kontain is installed (or Kontain is installed with KVM or KKM). 
*   Requires a Docker installation (if you are not using Vagrant box). 


### Procedure {#procedure}



1. Edit the Dockerfile and replace the base Java image with the Kontain Java image as shown below. 

    NOTE: The only Dockerfile change occurs in the FROM statement for the runtime environment image (see highlighted text, below); the rest of the Dockerfile is unchanged. Because the build environment is not affected by Kontain, you can still use the standard jdk Docker image as the builder.


<span style="text-decoration:underline;">Original Dockerfile (with the base image):</span>


```
    FROM adoptopenjdk/openjdk11:alpine AS builder
    COPY gs-rest-service/complete /app
    WORKDIR /app
    RUN ./mvnw install

    FROM adoptopenjdk/openjdk11:alpine-jre
    WORKDIR /app
    ARG APPJAR=/app/target/*.jar
    COPY --from=builder ${APPJAR} app.jar
    ENTRYPOINT ["java","-jar", "app.jar"]
```


<span style="text-decoration:underline;">Modified Dockerfile (with the Kontain Java image):</span>


```
    FROM adoptopenjdk/openjdk11:alpine AS builder
    COPY gs-rest-service/complete /app
    WORKDIR /app
    RUN ./mvnw install

    FROM kontainapp/runenv-jdk-11
    WORKDIR /app
    ARG APPJAR=/app/target/*.jar
    COPY --from=builder ${APPJAR} app.jar
    ENTRYPOINT ["java","-jar", "app.jar"]
```


2) Use the Docker build command to build a container with the Kontain Java image:


```
docker build -t example/kontain-java .
```


3) Run the Java workload (kontainer) with Kontain Monitor (KM):


```
    docker run -it --rm --runtime krun example/kontain-java
```



### What’s Next?  {#what’s-next}

If you want to experiment with Kontain using your own interpreted language application, see “[Using Kontain with Your Application](#using-kontain-with-your-application).” 


## Using Kontain with Your Application {#using-kontain-with-your-application}

This section covers how to package your application to run in a Kontain VM, with or without using containers and container management tools such as Docker and RedHat Podman. 

For information about the Kontain commands used in this section: `/opt/kontain/bin/km --help`

NOTE: The example scripts referenced in this section can be found in the /`opt/kontain/examples` directory. 


### Overview {#overview}

_For compiled language applications_, you first need to create a unikernel from your code. You can run a unikernel in KM, without a container, or you can package as a kontainer and run in Docker, as shown in [Tutorial #1, Part B](#tutorial-#1-part-b-build-and-run-a-kontainer-with-docker). 

To create a Kontain unikernel from a compiled language application, you can: 



*   [Link object files into a Kontain runtime-based executable](#linking-object-files-into-a-kontain-runtime-based-executable) (as shown in [Tutorial #1, Part A)](#tutorial-#1-part-a-create-and-run-a-unikernel)
*   [Run an unmodified Linux executable as a unikernel](#running-an-unmodified-executable-as-a-kontain-unikernel)
*   

<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Link object files into a muscl-libc executable"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Link object files into a muscl-libc executable](#heading=h.yd2bn1e61bzr) 

NOTE: Kontain provides convenience wrappers (`kontain-gcc` and `kontain-g++`), which we recommend you use for linking. 

_An interpreted language program_ can be run as a Kontain unikernel using pre-built Java, Python, and Node.js executables (kontainers). These [pre-built Kontain images are available on Docker Hub](https://hub.docker.com/u/kontainapp), listed as `kontainapp/runenv-&lt;language>:`



*   Jdk-11.0.8
*   Node-12.4 (js)
*   Python-3.7

These unikernels contain the unmodified executable linked with Kontain libraries and packaged as a Docker image for use in your container. 

You can use Docker to build and package your interpreted language application files with Kontain runtime into a new kontainer, then run the workload as a unikernel using `docker run` with the -`-runtime krun` flag. 



<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Tutorial #2, Build and Run a Java Kontainer"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Tutorial #2, Build and Run a Java Kontainer](#heading=h.53meyzn0z24j) provides an example of building and running a kontainer with Kontain Java runtime. You can adapt this procedure for use with Kontain Python or Kontain Node.js runtime.

Alternatively, you can pass your application files to a kontainer created from a Kontain pre-built unikernel, which allows you to bypass the step of creating a new kontainer with your code. You run your application using `docker run` or extract the files from the container and run locally, without Docker. 

For examples, see:



*   [Using Kontain Python](#using-kontain-python)
*   

<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Using Kontain Node.js"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Using Kontain Node.js](#heading=h.9gds329qwh4q)
*   [Using Kontain Java](#using-kontain-java)


### Linking Object Files into a Kontain Runtime-Based Executable {#linking-object-files-into-a-kontain-runtime-based-executable}

C, C++, and Go programs can be _converted _to a unikernel by relinking your code or object files with the Kontain runtime library.

To see this procedure with example code, go to: [Tutorial 1, Part A](#tutorial-#1-part-a-create-and-run-a-unikernel)



1. Compile the code (without linking) using gcc

For example:

 `gcc -c -o $dir/$file.o $dir/$file.c`



2. Link with object files with the Kontain runtime library to create a Kontain unikernel 

Use Kontain’s gcc wrapper for the linking operation, e.g., 


```
/opt/kontain/bin/kontain-gcc -o $dir/$file.km $dir/$file.o
```


Note that `.km` is the ELF file with the Kontain unikernel. 



3. Run the application as a unikernel in a Kontain VM

For example:


```
/opt/kontain/bin/km $dir/$file.km
```



### Running an Unmodified Executable as a Kontain Unikernel {#running-an-unmodified-executable-as-a-kontain-unikernel}

Kontain supports running some unmodified Linux executables as unikernels, providing the executable does not use glibc, for example, GOLANG built with `CGO_ENABLED=0`. 

NOTE: When running an unmodified Linux executable as a unikernel, Kontain will automatically load the required support into the Kontain VM. This code converts syscalls from the app to hypercalls Kontain VM can handle.

<span style="text-decoration:underline;">Known Limitation</span>: Kontain uses the musl implementation of the standard C library. Kontain currently does not fully support the glibc implementation. As a result, dynamically or statically linked executables using glibc, when run as a unikernel in Kontain VM, can cause a workload core dump. For more information about musl libc, see: [https://www.musl-libc.org/](https://www.musl-libc.org/). 

**Procedure**

This procedure assumes you are using the provided “HELLO WORLD” example script, below, but you can substitute your own non-libc GO file.



1. To compile GO and generate a unikernel:


```
CGO_ENABLED=0 go build -o $dir/$file.km $dir/$file.go

```



*   Option: To create an optimal unikernel, use these linker options:


```
CGO_ENABLED=0 go build -ldflags '-T 0x201000 -extldflags "-no-pie -static -Wl,--gc-sections"' -o test.km test.go

```



2. To run the unikernel in Kontain VM:


```
/opt/kontain/bin/km $dir/$file.km
```


**“Hello World” GO Script **


```
#dir=$(mktemp -d)   # reuse dir from the prior example
file=kontain-example-go
cat <<EOF > $dir/$file.go
package main

import (
  "fmt"
  "syscall"
)

func charsToString(ca []int8) string {
  s := make([]byte, len(ca))
  var lens int
  for ; lens < len(ca); lens++ {
     if ca[lens] == 0 {
       break
     }
     s[lens] = uint8(ca[lens])
   }
   return string(s[0:lens])
}

func main() {
    fmt.Println("Hello world !")
    utsname := syscall.Utsname{}
    syscall.Uname(&utsname)
    fmt.Printf("Machine=%s\n", charsToString(utsname.Machine[:]))
    fmt.Printf("Sysname=%s\n", charsToString(utsname.Sysname[:]))
}
EOF
```



### Linking Object Files Into a Kontain Unikernel {#linking-object-files-into-a-kontain-unikernel}

Executables built using musl libc runtime (e.g. for Alpine Linux) can be run as a Kontain unikernel by linking existing object files into a Kontain runtime-based executable.

NOTE: Using the provided kontain-gcc and kontan-g++ wrappers helps in picking the correct flags and libraries. You can pass the` -kv` (kontain verbose) flag to see which commands are being called by kontain-gcc and kontain-g++. 

Procedure



1. Build the musl-based executable with the kontain-gcc wrapper: 


```
/opt/kontain/bin/kontain-gcc 
```


EXAMPLE: 


```
/opt/kontain/bin/kontain-gcc -alpine -o $dir/$file $dir/$file.o

```



2. Validate the result running as a unikernel in a Kontain VM:


```
/opt/kontain/bin/km $dir/$file
```


The output for the example program would look something like this:


```
Hello World from the following runtime environment:
sysname         = kontain-runtime
nodename        = node-p330
release         = 4.1
version         = preview
machine         = kontain_VM
```



### Using Kontain Python  {#using-kontain-python}

Let's run a simple Python application with a pre-built Python unikernel packaged as a kontainer and available on Docker Hub.

First, check what os.uname() reports:


```
docker run --runtime krun --rm  kontainapp/runenv-python -c 'import os; print(os.uname())'
```


EXAMPLES:



*   Using Docker: 


```
docker run --runtime krun -it --rm kontainapp/runenv-python -c "import os; print(os.uname())"
```


To run a small service listening to http:


```
docker run --runtime krun --rm -p 8080:8080 -v /opt/kontain/examples/python/:/scripts \
   kontainapp/runenv-python  /scripts/micro_srv.py
```


To access it, use: 

`curl localhost:8080`. 

Note that the Python interpreter is running as a unikernel in Kontain VM, while all user experience is vanilla Docker.



*   To run locally, without Docker:


```
mkdir try-python
cd try-python
docker create --name kpython kontainapp/runenv-python
docker export kpython | tar xvf -
docker rm kpython
#
# And now you can run python in Kontain locally:
./usr/local/bin/python -c 'import os; print(os.uname())'
# get back when done
cd ..
```


Note that `./usr/local/bin/python` is really a symlink to /opt/kontain/bin/km. KM (Kontain Monitor) will find the actual unikernel to run by adding `.km` to its own name, so the actual binary running in Kontain VM will be a python unikernel from `./usr/local/bin/python.km`


### 


### Using Kontain Node.js (javascript) {#using-kontain-node-js-javascript}

EXAMPLES:



*   Use Docker to run a small http server from `node/examples`:


```
docker run --runtime krun -it --rm -p 8080:8080 -v /opt/kontain/examples/:/scripts \
   kontainapp/runenv-node  /scripts/micro_srv.js
```


To access it, use: 

`curl localhost:8080`. 



*   To run locally, without Docker:


```
mkdir try-node
cd try-node
docker create --name knode kontainapp/runenv-node
docker export knode | tar xvf -
docker rm knode
#
# And now you can run node in Kontain locally:
./node /opt/kontain/examples/node/micro_srv.js
# get back when done
cd ..
```



#### Using Kontain Java  {#using-kontain-java}

EXAMPLES: 



*   Use Docker to run a simple Hello World example:


```
docker run --rm --runtime krun \
   -v /opt/kontain/examples/:/scripts --env CLASSPATH=/scripts/java \
   kontainapp/runenv-java-11 Hello

```



*   To run locally, without Docker:


```
mkdir try-java
cd try-java
docker create kontainapp/runenv-java-11
docker export kjava | tar xvf -
#Java needs multiple shared libs, so the command to run it locally is a bit more complex
JL=`pwd`/opt/kontain/java/lib \
   /opt/kontain/bin/km \
   --putenv=CLASSPATH=/opt/kontain/examples/java/ \
   --putenv=LD_LIBRARY_PATH=$JL/server:$JL/jli:$JL:/opt/kontain/runtime/:`pwd`/lib64 \
   ./opt/kontain/java/bin/java.kmd Hello
# get back when done
cd ..
```



## Using a Snapshot to Speed Startup  {#using-a-snapshot-to-speed-startup}

To speed startup time of an application with a long warm-up cycle, Kontain provides a mechanism to create a "snapshot" unikernel.

In Kontain, a snapshot is an ELF file that contains a point-in-time image of a running KM guest process. When a KM process is resumed, the guest process continues from the point where the snapshot was taken.

There are two ways to create a KM snapshot:



1. The snapshot can be triggered by an API called from the workload. The guest program links with the KM API and calls `snapshot.take()`, or
2. The snapshot is created via an external `km_cli` running on the host and communicating with Kontain Monitor (KM). 

A KM snapshot file is an ELF format core file with KM-specific records in the NOTES section. This means that KM snapshot files can be read by standard `binutil` tools.

NOTE: One snapshot per VM is supported; coordination of snapshots for multi-process workloads is not currently supported.


### Java API {#java-api}


```
package app.kontain.snapshots;
...
new Snapshot().take("test_snap", "Testing snapshot");
```



### Python API {#python-api}

From `kontain import snapshots`


```
    snapshots.take(live=True)
```


See `examples/python/README.md` for details on using the API in Python.


## Debugging Kontain Workloads  {#debugging-kontain-workloads}

Kontain supports workload (unikernel) debugging via core dumps and `GDB`, as well as live debugging in GDB. 

GDB-based GUI tools, including Visual Studio Code’s built-in debugger, are also supported. For more information about debugging via VS Code, see this _[Debugging Kontain Unikernels](https://docs.google.com/document/d/17s0QY73C_x1LEOXzkTl9MPKrNGo7PSaD-f9oZ8phkkI/edit?usp=sharing)_ guide.

For more information about the GDB commands referenced in this section, see: [https://sourceware.org/gdb/current/onlinedocs/gdb/](https://sourceware.org/gdb/current/onlinedocs/gdb/)

For information about the Kontain commands referenced in this section, go to:  \
`/opt/kontain/bin/km --help`


### Analyzing Core Dumps {#analyzing-core-dumps}

A workload running as a unikernel in Kontain VM will generate a core dump in the same case(s) it would while running on Linux. 

You can analyze a Kontain core dump the same as you would a regular Linux core dump, e.g. 


```
gdb program.km kmcore
```


Where `kmcore` is the default file name in Kontain. 

To use a different file name, use this flag:

`--coredump=file` 


### Live Debugging from the Command Line {#live-debugging-from-the-command-line}

To attach a standard GDB client to a Kontain workload, you need to instruct the Kontain Monitor GDB server to listen for a client connection. 

The following flags control Kontain Monitor activation of the internal GDB server:


```
-g[port] - stop before the workload entry point and wait for the gdb client to connect, the default port is 2159
--gdb_listen - allow the workload to run but the km gdb server will wait in the background for a gdb client connection
```


You can connect to the GDB server, disconnect, and reconnect as often as you wish until the workload completes. When you connect to the KM GDB server, all workload threads will be paused until the GDB client starts them using the `cont`, `step`, or `next` command.

NOTE: KM uses a dedicated signal (currently # 63) to coordinate and pause workload threads. To avoid GDB program stops on this internal signal, use GDB `handle nostop`, for example:

 `handle SIG63 nostop`

This instruction can be used at each debugging session, or you can add it to the `~/.gdbinit` file.

<span style="text-decoration:underline;">Known Issue</span>: GDB follow-fork-mode cannot be used to follow the child process after a fork. To enable debugging of a child process, you can add a variable to the parent KM environment. For more information, see “[Debugging Child Processes and exec Workloads](#debugging-child-processes-and-exec-workloads).”


#### KM GDB Example {#km-gdb-example}



1. Start a workload from KM with GDB debugging enabled, e.g.,


```
[someone@work ~]$ /opt/kontain/bin/km -g ./tests/hello_test.km
```



    KM will respond, e.g,


```
./tests/hello_test.km: Waiting for a debugger. Connect to it like this:
        gdb -q --ex="target remote localhost:2159" ./tests/hello_test.km
GdbServerStubStarted

```



2. Use the provided information to attach the GDB client to the workload debugger, e.g.,


```
[someone@work ~]$ gdb -q --ex="target remote localhost:2159" ./tests/hello_test.km
Remote debugging using localhost:2159
Reading /home/paulp/ws/ws2/km/tests/hello_test.km from remote target...
warning: File transfers from remote targets can be slow. Use "set sysroot" to access files locally instead.
Reading /home/paulp/ws/ws2/km/tests/hello_test.km from remote target...
Reading symbols from target:/home/paulp/ws/ws2/km/tests/hello_test.km...
0x0000000000201032 in _start ()
(gdb)
```



## Appendix


## Topics {#topics}

[Using a Kontain AMI on AWS](#using-a-kontain-ami-on-aws)

[Installing Kontain on Your Own Linux VM](#installing-kontain-on-your-own-linux-vm)

[Runtime Config for Docker|https://github.com/kreative-kat/ko_ug_draft/wiki/Home/_edit#runtime-config-for-docker-runtime-config-for-docker](#runtime-config-for-docker)

[Using Docker Runtime](#using-docker-runtime)



<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Using Kontain with Azure"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Using Kontain with Azure](#heading=h.1k7avubfox39)

[Using Kontain with Kubernetes](#using-kontain-with-kubernetes)

[Debugging Child Processes and exec Workloads](#debugging-child-processes-and-exec-workloads) 


## Using a Kontain AMI on AWS {#using-a-kontain-ami-on-aws}

For AWS non-metal installations, Kontain provides an AWS AMI with Ubuntu 20.10, Kontain, and Docker pre-installed. A KKM module (included) enables virtualization.

This is a public AMI with the following attributes: 



*   Region:  `us-west-1`
*   AMI Name: `Kontain_ubuntu_20.04` 
*   Owner ID: `782340374253` 
*   Image ID: `ami-08631510bd83083bf` (IMPORTANT: This Image ID is subject to change)

To use the Kontain AMI in your AWS environment:



1. Verify the current AMI image ID:

    ```
    aws ec2 describe-images --owners 782340374253  --filters "Name=name,Values=Kontain_ubuntu_20.04" --query 'sort_by(Images, &CreationDate)[-1].[ImageId]'  --output text
    ```


2. Create a VM on AWS, replacing [$image_id] in the following with the verified image ID from  \
step 1:

    ```
    aws ec2 create-key-pair --key-name aws-kkm --region us-west-1
    aws ec2 run-instances --image-id $image_id --count 1 --instance-type t2.micro --region us-west-1 --key-name aws-kkm
    # before next step save the key to ~/.ssh/aws-kkm.pem and chown it to 400
    ```


3. Log in (ssh) to the VM you just created. 

**NEXT STEP:** 

The Docker version installed with the Kontain AMI needs to be configured to work with Kontain. See“[Runtime Config for Docker](#runtime-config-for-docker).”


## Installing Kontain on Your Own Linux VM {#installing-kontain-on-your-own-linux-vm}

Kontain provides a script that downloads and installs Kontain files onto your host Linux VM. This script, `kontain-install.sh`, validates the Kontain installation by executing a simple unikernel in a Kontain VM. 

The script untars the Kontain release contents into `/opt/kontain`.

NOTE: This installation procedure assumes root access on the host machine. 


### Prerequisites {#prerequisites}



1. A Linux VM that meets Kontain requirements: 
*   Linux kernel version 4.x (for KKM) or 5.x (for KVM)  \
To check your kernel version, use: `uname -a`
*   Ubuntu 20 or Fedora 32 (recommended)
2. <span style="text-decoration:underline;">Virtualization enabled on the installation kernel</span>: 

    KVM installed and read/writable, or Kontain Kernel Module (KKM) installed. (See ["Do I need KVM or KKM?"](#do-i-need-kvm-or-kkm)) 


    To check for the presence of kvm: 


        `lsmod | grep kvm` 


    To verify that /dev/kvm exists and has read/write permissions


        `ls -l /dev/kvm`.

3. <span style="text-decoration:underline;">wget</span>: On most Linux distributions, wget is installed by default. 

    To verify installation, type `wget`. 


    To download wget:


        Fedora: `sudo dnf install wget`. 


        Ubuntu: `sudo apt-get install wget`



### Running the Kontain Install Script {#running-the-kontain-install-script}



1. Create an opt/kontain directory for the installation:

    ```
    sudo mkdir -p /opt/kontain ; sudo chown -R $(whoami) /opt/kontain
    ```


2. Use wget to download and run the installation script 


```
wget 
https://raw.githubusercontent.com/kontainapp/km-releases/master/kontain-install.sh -O - -q | bash
```



    Alternatively, you can clone the Kontain git repository and run the installation script directly. Note that wget is still being used to pull the bundle:


```
    git clone https://github.com/kontainapp/km-releases
    ./km-releases/kontain-install.sh
```



### Installing a Non-default Version of Kontain {#installing-a-non-default-version-of-kontain}

The Kontain installation script will download and install the release version referenced in the <code>[default-release](https://github.com/kontainapp/km-releases/blob/master/default-release)</code> file in the Kontain repo. If you prefer to install a different release, you can pass the release name to the install script as the first argument. 

<span style="text-decoration:underline;">Example</span>: 

To install v0.1-beta2-demo:


```
wget https://raw.githubusercontent.com/kontainapp/km-releases/master/kontain-install.sh -q
chmod a+x ./kontain-install.sh; ./kontain-install.sh v0.1-beta2-demo
```



### Validating the Installation {#validating-the-installation}

The installation script automatically executes a simple unikernel in a Kontain VM and prints "Hello world".

**Next steps: **

Be sure you have Docker installed and [configured to run with Kontain](#runtime-config-for-docker). 


## Runtime Config for Docker {#runtime-config-for-docker}

To use Kontain with Docker, you will need to have Docker installed and configured. 

If you are using Kontain on the preconfigured Vagrant Cloud Linux VM, then you already have Docker installed and pre-configured to use with Kontain. 

If you are using the Kontain AWS AMI or if you installed Kontain from a script, you will need to configure Docker to use Kontain runtime (krun).



1. Edit `/etc/docker/daemon.json` (using sudo to run your editor) and add the following:


```
 {
    "default-runtime": "runc",
    "runtimes": {
      "krun": {
        "path": "/opt/kontain/bin/krun"
      },
      "crun": {
        "path": "/opt/kontain/bin/crun"
      }
    }
  }

```



2. Restart Docker for the change to take effect:


```
sudo systemctl reload-or-restart docker.service

```



3. Test your Docker configuration. 

In this example we’ll use krun to run a Python kontainer:


```
docker pull kontainapp/runenv-python
docker run -it --runtime krun kontainapp/runenv-python -c "import os; print(os.uname())"
```


Your output should look like this:


```
posix.uname_result(sysname='kontain-runtime', nodename='ddef05d46147', release='4.1', version='preview', machine='kontain_KVM')
```



## Using Docker Runtime {#using-docker-runtime}

Running a workload in Docker using Kontain runtime (krun) requires Docker configuration. (See “[Runtime Config for Docke](#runtime-config-for-docker)r”).

When you use Kontain runtime krun, `docker exec `and all subprocesses are automatically wrapped in dedicated Kontain VMs (one VM per process). 

You can also run a Kontain workload using Docker default runtime, but `docker exec `and any subprocesses will circumvent Kontain encapsulation.


```
docker run --rm -v /opt/kontain/bin/km:/opt/kontain/bin/km:z --device /dev/kvm kontain-hello
```


NOTE: `--device /dev/kkm` on platforms with Kontain KKM module (e.g. AWS)

You will need to pass the necessary information to Docker, for example:


```
docker run -it --rm \
    --device /dev/kvm \
    -v /opt/kontain/bin/km:/opt/kontain/bin/km:z \
    -v /opt/kontain/runtime/libc.so:/opt/kontain/runtime/libc.so:z \
    example/kontain-java
```


NOTE: On platforms with KKM installed, use `--device /dev/kkm`


## Using Kontain with Azure {#using-kontain-with-azure}

Azure supports nested virtualization for some instance sizes. For more information, see: [Nested Virtualization in Azure | Azure Blog and Updates](https://azure.microsoft.com/en-us/blog/nested-virtualization-in-azure/) 

The Kontain CI/CD process uses Standard_D4s_v3 instance size.

To use Kontain on an Azure VM: 



1. Create a Standard_D4s_v3 instance (see example, below) 
2. ssh to the VM you just created
3. Install Kontain &lt;SEE Install Kontain From a Script??>
4. Now you can run Kontain &lt;SEE ??>

EXAMPLE: 

Assuming you have Azure CLI installed and you are logged in to Azure, you can create a Standard_D4s_v3 instance as shown below, replacing the username and password or using ssh keys as desired:


```
    az group create --name myResourceGroup --location westus
    az vm create --resource-group myResourceGroup --name kontain-demo --image Canonical:UbuntuServer:18.04-LTS:latest --size Standard_D4s_v3 --admin-username kontain --admin-password KontainDemo1-now?
```



## Using Kontain with Kubernetes  {#using-kontain-with-kubernetes}

Kubernetes needs to be configured to run Kontain workloads in a Kontain VM: 



*   Kontain Monitor (KM) must be installed onto each Kubernetes node where a kontainer will be deployed. 
*   A device manager for the kernel virtualization (KVM or KKM) device is needed to ensure that workloads are scheduled onto the correct node. 

KontainD is a DaemonSet that serves both as an installer for Kontain and as a device manager for KVM/KKM devices on a Kubernetes cluster. 

To deploy the latest version of `kontaind`, run:


```
kubectl apply \
  -f https://github.com/kontainapp/km-releases/blob/master/k8s/kontaind/deployment.yaml?raw=true
```


Alternatively, you can download and modify the yaml:


```
wget https://github.com/kontainapp/km-releases/blob/master/k8s/kontaind/deployment.yaml?raw=true -O kontaind.yaml
```


To verify, type:


```
kubectl get daemonsets
```


The number of DESIRED and READY `kontaind` DaemonSets should match, e.g.:


```
NAME               DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
kontaind           1         1         1       1            1           <none>          84d
```



## Debugging Child Processes and `exec `Workloads {#debugging-child-processes-and-exec-workloads}

GDB follow-fork-mode cannot be used to follow the child process after a fork. This is because, when a Kontain workload forks, it inherits debug settings from the forking process, e.g.,



*   If the parent waited for GDB `attach `before starting up, so will the child.
*   If the parent listened for a GDB client `attach `in the background, the child will do the same.
*   Each forked workload will be listening on a new network port.
    *   The new network port is the next free port that is higher than the parent's gdb network port.
    *   If most ports are in use, port number will wrap at 64*1024.

To enable debugging of a child process, add this variable to the parent KM environment: 


```
KM_GDB_CHILD_FORK_WAIT
```


The value of this variable is a regular expression that is compared to the name of the workload. If there is a match, the child process will pause and wait for the GDB client to connect to the KM GDB server. 

First, look up which port to connect. This information is in a message from the child process KM and will look something like:


```
19:07:08.481122 km_gdb_attach_messag 319  1001.km      Waiting for a debugger. Connect to it like this:
        gdb -q --ex="target remote work:2160" /home/paulp/ws/ws2/km/tests/gdb_forker_test.km
GdbServerStubStarted
```


To attach, use:


```
gdb -q --ex="target remote localhost:2160"
```


When a workload process exec()'s, the GDB `catch exec` command will allow the GDB client to gain control after the `exec `call successfully completes

For more information about Kontain debugging, go to the Debugging guide ( TBD - add link)


## Known Issues and Limitations  {#known-issues-and-limitations}


### Language systems and libraries {#language-systems-and-libraries}



*   CPU affinity API() are silently ignored
*   Some of the huge ML packages (e.g. TensorFlow) are not tested with Python.km
*   Native binaries (with glibc) are experimental; although we test them in the CI, these may have issues 
*   Language runtime base images are provided for a single version per language, e.g., Python 3.7 only, not Python 2 or Python 3.8.


### Kontain Monitor  {#kontain-monitor}



*   There is no management plane to enumerate all running Kontain VMs
*   Using snapshots: 
    *   Floating point status is not retained across snapshots
    *   Snapshots are per VM - coordinated snapshot for parent + children is currently not supported.
*   Only a small subset of /proc/self is implemented (the one we saw being used in Node.js, python 3 and jvm 11)
*   getrlimit/setrlimit are not virtualized and are redirected to the host


### Debugging {#debugging}



*   GDB:
    *   Stack trace through a signal handler is not useful
    *   Handle variables in thread local storage - currently ‘p var’ would generate an error
    *   Floating point registers not supported
    *   KM GDB server testing has been done using gdb client with version "GNU gdb (GDB) Fedora 9.1-5.fc32".


### Docker and Kubernetes {#docker-and-kubernetes}



*   Docker installations using Ubuntu SNAP are not supported  When Docker is installed on Ubuntu using `snap`, the location of config file and the name of the service are different. You can consult Snap and Docker documentation for correct location and names, or you can remove the Snap version and re-install Docker using apt-get
*   Kontaind uses a device plugin that has bugs, resulting in (rare) refusal to provide access to /dev/kvm. Workaround: re-deploy kontaind.
*   krun runtime is missing 'checkpoint/resume' implementation
*   krun is not used on Kubernetes yet - use regular runtimes there


### Limitations on code running as unikernel {#limitations-on-code-running-as-unikernel}



*   The code shouldn't use unsupported system calls
*   VM monitor will report an error as "Unimplemented hypercall". Payload will abort
*   Apps like Java or Python or Node are good with this requirement


## FAQs  {#faqs}



*   Is it OSS?

    These are binary-only releases. Kontain code is not open source and is maintained in a private repo. However, we are more than happy to collaborate with people who would like to hack on the code with us! Get in touch by opening an issue or emailing us: info@kontain.app

*   What if I don’t use the latest Linux distro? Do you support earlier Linux distributions?

    We recommend Ubuntu x.x and Fedora x.x distributions because we have done extensive testing with these. Earlier Linux distributions are not fully supported due to limited testing.

*   Is the Kontain Vagrant box only available through virtualbox? 

    Currently, virtualbox is the only provider for _kontain/beta2-kkm_ box. If you'd like to suggest a different provider, please submit an issue. 

*   What can I use for virtualization if I don’t have access to KVM? 

    You can install the Kontain kernel module (KKM). For more information, contact info@Kontain.app

*   Can I view Kontain interaction with KVM?

    You can use `trace-cmd record` and `trace-cmd report` to observe kvm activity. [For more details on trace-cmd see](https://www.linux-kvm.org/page/Tracing).

*   _Placeholder for additional FAQs - TBD_
# # 