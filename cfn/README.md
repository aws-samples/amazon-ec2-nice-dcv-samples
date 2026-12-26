## About CloudFormation templates

### Notice

Operating systems such as AlmaLinux, Debian, Kali Linux, and those that have reached end of life *are not supported* by DCV and *may not work*.

Refer to [DCV Requirements page](https://docs.aws.amazon.com/dcv/latest/adminguide/servers.html#requirements) for list of supported operating systems.

### Requirements

- EC2 instances *must* be provisioned in a subnet with *outbound IPv4 internet connectivity*
- To use [Amazon CloudFront](https://aws.amazon.com/cloudfront/), [VPC DNS](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html#vpc-dns-support) attributes `enableDnsSupport` and `enableDnsHostnames` must be enabled.

Above configuration are enabled in [default VPC](https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc.html)

### Availability

- Verify instance type [Region](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-regions.html) and [AZ](https://repost.aws/knowledge-center/ec2-instance-type-not-supported-az-error) availability.
- Check the [On-Demand Instance quota](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html#on-demand-instance-quotas) value of your desired instance type and request quota increase where necessary.  
- MarketPlace AMI ([AlmaLinux](https://aws.amazon.com/marketplace/seller-profile?id=529d1014-352c-4bed-8b63-6120e4bd3342), [CentOS](https://aws.amazon.com/marketplace/seller-profile?id=045847c6-6990-4bdb-b490-0b159744e3a4), [Kali Linux](https://aws.amazon.com/marketplace/seller-profile?id=3fd16b5c-a3f6-43b5-b254-0a6ae8f6a350), [Rocky Linux](https://aws.amazon.com/marketplace/seller-profile?id=01538adc-2664-49d5-b926-3381dffce12d)): subscribe before using. Some Marketplace AMIs may only support specific instance types, visit the corresponding page to view available options.
- [Deep Learning AMI](#about-dlami-template): verify Region availability before using. You can use AWS CLI command `aws ssm get-parameters-by-path --recursive --path /aws/service/deeplearning/ami --region <REGION_CODE>)`. DLAMIs are not available if it returns `aws/service/deeplearning is not a valid namespace` error message.

### License Agreement

Usage indicate license agreement acceptance of all software that is installed on EC2 instance, which include (but not limited to) the following

- NVIDIA [GRID](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nvidia-GRID-driver.html), NVIDIA [Gaming](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nvidia-gaming-driver.html) and [AMD](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-amd-driver.html) drivers are for AWS customers only. You are bound by their respective End User License Agreements upon installation of software.
- Template may use [Certbot](https://certbot.eff.org/) (Linux) or [Posh-ACME](https://poshac.me/docs/latest/) (Windows), which are released under [Apache](https://github.com/certbot/certbot/blob/main/LICENSE.txt) and [MIT](https://github.com/rmbolger/Posh-ACME/blob/main/LICENSE) license respectively, to request and install [Let's Encrypt](https://letsencrypt.org/) TLS certificate. You are bound by [Let's Encrypt Subscriber Agreement](https://letsencrypt.org/repository/#let-s-encrypt-subscriber-agreement)
- Templates may offer the option to install [Webmin](https://github.com/webmin/webmin) and/or [Docker Engine](https://docs.docker.com/engine/), which are released under [BSD-3-Clause](https://github.com/webmin/webmin?tab=BSD-3-Clause-1-ov-file) and [Apache License](https://github.com/moby/moby/blob/master/LICENSE) respectively.
- Windows template uses [Chocolatey](https://chocolatey.org/), which is released under [Apache](https://github.com/chocolatey/choco/blob/develop/LICENSE) license, to install software
- DLAMI template installs [Visual Studio Code](https://github.com/microsoft/vscode) which is released under [MIT-0](https://github.com/microsoft/vscode/blob/main/LICENSE.txt) license, and includes [AWS Toolkit for Visual Code](https://aws.amazon.com/visualstudiocode/) and other useful extensions.
- DCV usage indicates acceptance of [DCV EULA](https://www.amazondcv.com/eula.html)

## Deploying from CloudFormation console

Download `<OS>-NICE-DCV.yaml` CloudFormation file where `<OS>` is the desired operating system.

Login to AWS [CloudFormation console](https://console.aws.amazon.com/cloudformation/home#/stacks/create/template).

### Creating CloudFormation stack

To [create CloudFormation stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-create-stack.html#create-stack), choose **Create stack** at top right of the **Stacks** page, and then choose **With new resources (standard)**.
Choose **Upload a template file**, click **Choose File** to select your downloaded `.yaml` file, and click **Next**.
Enter a **Stack name** and specify parameters values.

### CloudFormation Parameters

In most cases, the default values are sufficient. You will need to specify values for `vpcID`, `subnetID` and `ec2KeyPair` (Linux). For security reasons, configure `ingressIPv4` and `ingressIPv6` to your IP address.

*You can use [VPC-NICE-DCV.yaml](VPC-NICE-DCV.yaml) to create a dual-stack public subnet*

#### EC2

- `ec2Name` : name of EC2 instance
- `ec2KeyPair` (Linux) : [EC2 key pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) for [SSH access](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html#connect-linux-inst-sshClient). [Create a key pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-key-pairs.html) if you do not have one
- `osVersion` (where applicable) : operating system version and processor architecture (Intel/AMD x86_64 or [Graviton](https://aws.amazon.com/ec2/graviton/) arm64). Default is latest version and arm64
- `imageId` (where applicable) : [System Manager Parameter](https://aws.amazon.com/blogs/compute/using-system-manager-parameter-as-an-alias-for-ami-id/) path to AMI ID
- `instanceType` : appropriate [instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html). *The instance type you specify must matches the selected processor architecture.*  Default is `t4g.medium` and `t3.medium` for arm64 and x86_64 architecture respectively
- `ec2TerminationProtection` : enable [EC2 termination protection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_ChangingDisableAPITermination.html) to prevent accidental deletion. Default is `Yes`

#### DCV

- `driverType` (Windows) : graphics driver to install
  - [`DCV-IDD`](https://docs.aws.amazon.com/dcv/latest/adminguide/doc-history-release-notes.html#dcv-2023-1-16220) (default) : Indirect Display Driver (IDD) that optimizes the graphics pipeline for higher frame rates and significantly reduces overall CPU usage
  - [`DCV`](https://docs.aws.amazon.com/dcv/latest/adminguide/setting-up-installing-winprereq.html#setting-up-installing-general) (Windows Server 2016)
  - [`NVIDIA-GRID`](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nvidia-GRID-driver.html) (G instance family) : for professional visualization applications
  - [`NVIDIA-Gaming`](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nvidia-gaming-driver.html) ([G7](https://aws.amazon.com/ec2/instance-types/g7/), [G7e](https://aws.amazon.com/ec2/instance-types/g7e/), [G6](https://aws.amazon.com/ec2/instance-types/g6/), [G6e](https://aws.amazon.com/ec2/instance-types/g6e/), [G5](https://aws.amazon.com/ec2/instance-types/g5/), [G4dn](https://aws.amazon.com/ec2/instance-types/g4/#Amazon_EC2_G4dn_Instances)  instance) : contain optimizations for gaming
  - [`NVIDIA-Tesla`](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/public-nvidia-driver.html) ([NVIDIA GPU](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html#nvidia-driver-instance-type) instance) : for compute workloads. Windows graphics will be handled by IDD driver
    - Use `teslaDriverVersion` to specify the [driver version](https://docs.nvidia.com/datacenter/tesla/index.html) to install.
  - [`AMD`](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-amd-driver.html#download-amd-driver) ([G4ad](https://aws.amazon.com/ec2/instance-types/g4/#Amazon_EC2_G4ad_instances) instance)
  - `none` : do not install any driver

*IDD, DCV and NVIDIA GRID driver [supports](https://docs.aws.amazon.com/dcv/latest/adminguide/setting-up-installing-winprereq.html#setting-up-installing-general) custom display resolution, up to four monitors and 4K resolution.*

*NVIDIA Tesla driver operates in headless TCC (Tesla Compute Cluster) [mode](https://docs.nvidia.com/nsight-visual-studio-edition/reference/index.html#setting-tcc-mode-for-tesla-products), and only support compute workloads. NVIDIA GRID and Gaming drivers operate in WDDM (Windows Display Driver Model) mode, and support both compute and graphics workloads.*
  
*If GPU driver installation does not work, you can select `DCV-IDD` or `none` option, and install driver manually. Refer to [Prerequisites for accelerated computing instances](https://docs.aws.amazon.com/dcv/latest/adminguide/setting-up-installing-winprereq.html#setting-up-installing-graphics) for GPU driver installation and configuration guidance.*

- `sessionType` (Linux) : [session type](https://docs.aws.amazon.com/dcv/latest/adminguide/managing-sessions-intro.html) and [GPU driver installation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html) option
  - `virtual`(default) or `virtual*`: Virtual session supports [multi-screen](https://docs.aws.amazon.com/dcv/latest/userguide/using-multiple-screens.html) across up to [four monitors](https://docs.aws.amazon.com/dcv/latest/adminguide/config-param-ref.html#paramref.display.max-num-heads), and up to [4K resolution](https://docs.aws.amazon.com/dcv/latest/adminguide/config-param-ref.html#paramref.display.max-head-resolution). 
  [Multiple virtual sessions](#multiple-virtual-sessions) are allowed on a single DCV server. 
    - [Linux with Wayland](https://docs.aws.amazon.com/dcv/latest/adminguide/setting-up-installing-linux-wayland.html) supports virtual sessions only
    - [Linux with X11](https://docs.aws.amazon.com/dcv/latest/adminguide/setting-up-installing-linux-x11.html): DCV uses dedicated X server instance, `Xdcv`, and runs a desktop environment inside the X server 
  - `console` or `console-with-*`: DCV captures content of desktop screen which is rendered by X server (Xorg)
  - `console-(Xdcv)*`: console session served by [Xdcv](https://docs.aws.amazon.com/dcv/latest/adminguide/xdcv-console-sessions.html) providing dynamic resizing and multi-monitor support
  - `*-with-NVIDIA_GRID_Driver` (G instance family) : install [NVIDIA GRID](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nvidia-GRID-driver.html) driver ([NVIDIA RTX Virtual Workstation (vWS)](https://www.nvidia.com/en-us/design-visualization/virtual-workstation/) mode)
  - `console-with-NVIDIA_Gaming_Driver` ([G7](https://aws.amazon.com/ec2/instance-types/g7/), [G7e](https://aws.amazon.com/ec2/instance-types/g7e/), [G6](https://aws.amazon.com/ec2/instance-types/g6/), [G6e](https://aws.amazon.com/ec2/instance-types/g6e/), [G5](https://aws.amazon.com/ec2/instance-types/g5/), [G4dn](https://aws.amazon.com/ec2/instance-types/g4/#Amazon_EC2_G4dn_Instances) instance) : install [NVIDIA Gaming](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/nvidia-gaming-driver.html) driver
  - `*-with-NVIDIA_repo_Driver` ([NVIDIA GPU](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html#nvidia-driver-instance-type) instance, e.g. [P6](https://aws.amazon.com/ec2/instance-types/p6/), [G5g](https://aws.amazon.com/ec2/instance-types/g5g/)) : install latest [NVIDIA Tesla](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/public-nvidia-driver.html) (also know as NVIDIA Data Center GPU) driver from [NVIDIA repository](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/index.html). Refer to [NVIDIA Driver Installation Guide](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/introduction.html) for supported OS (`$distribution`) and architecture (`$arch`)
  - `*-with-AmazonLinux_repo_Driver` (x86_64 Amazon Linux): install NVIDIA drivers from [Amazon Linux](https://docs.aws.amazon.com/linux/al2023/release-notes/relnotes-2023.7.20250331.html) repository
  - `*-with-Ubuntu_repo_Driver` (Ubuntu) : install [pre-compiled NVIDIA modules](https://documentation.ubuntu.com/server/how-to/graphics/install-nvidia-drivers/#installing-the-pre-compiled-nvidia-modules-for-your-kernel) from [Ubuntu repository](https://documentation.ubuntu.com/server/how-to/graphics/install-nvidia-drivers/)
  - `*-with-NVIDIA_runfile_Driver` (NVIDIA [GPU instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html#nvidia-driver-instance-type)) : install NVIDIA Tesla driver using [runfile installer](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/#runfile-installation) from [driver downloads](https://www.nvidia.com/Download/Find.aspx).
    - Use `teslaDriverVersion` to specify the [driver version](https://docs.nvidia.com/datacenter/tesla/index.html) to install
  - `virtual-with-*-GPU_Sharing` (x86_64 Linux with X11 NVIDIA [GPU instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html#nvidia-driver-instance-type)) :  install NVIDIA drivers with [GPU sharing](https://docs.aws.amazon.com/dcv/latest/adminguide/manage-gpu.html) enabled 

*For Linux with X11, templates configure *multi-user.target* [run level](https://tldp.org/LDP/sag/html/run-levels-intro.html) for `virtual` sessions, and  *graphical.target* run level for `console*` and `virtual*GPU_sharing` session types. Graphical target is required for Linux with Wayland*

*Due to various combinations of drivers, OSs and instance types, GPU driver installation may not work. You can [troubleshoot](#troubleshooting) the installation, or select `console` or `virtual` option to install driver manually. Refer to [Prerequisites for Linux DCV servers](https://docs.aws.amazon.com/dcv/latest/adminguide/setting-up-installing-linux-prereq.html#linux-prereq-gpu) for GPU driver installation and configuration guidance.*

- `teslaDriverVersion` (where applicable) : [Tesla driver version](https://docs.nvidia.com/datacenter/tesla/index.html) to install when `NVIDIA-Tesla` or `*-NVIDIA_runfile_Driver` option is selected
- `listenPort` : DCV server TCP and UDP [listen ports](https://docs.aws.amazon.com/dcv/latest/adminguide/manage-port-addr.html). Number must be higher than 1024 and default is `8443`
- `installReverseProxy` (Windows and most Linux): install reverse web proxy to allow DCV access on standard HTTPS port 443. This option does not support QUIC UDP transport protocol.  Default is `No`

#### Network

- `vpcID` : [VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) with internet connectivity. Select [default VPC](https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc.html) if unsure
- `subnetID` : subnet in selected VPC with internet connectivity. Select subnet in default VPC if unsure. Ensure your specified `instanceType` is available in your selected subnet AZ
- `displayPublicIP` : set this to `No` for EC2 instance in a subnet that will not receive [public IPv4 address](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html#concepts-public-addresses). EC2 private IP will be displayed in CloudFormation Outputs section instead. Default is `Yes`
- `assignStaticIP` : associates a static public IPv4 address using [Elastic IP address](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html) to prevent assigned IPv4 address from changing every time EC2 instance is stopped and started. Associated charges are listed on [Elastic IP Addresses on Amazon EC2 Pricing, On-Demand Pricing](https://aws.amazon.com/ec2/pricing/on-demand/#Elastic_IP_Addresses) page. Default is `Yes`

#### Remote Access

- `ingressIPv4` : allowed IPv4 source prefix to DCV, SSH(Linux), RDP(Windows) and Webmin(Linux) ports, e.g. `1.2.3.4/32`. Get your source IP from [https://checkip.amazonaws.com](https://checkip.amazonaws.com). Default is `0.0.0.0/0`
- `ingressIPv6` : allowed IPv6 source prefix to DCV, SSH(Linux), RDP(Windows) and Webmin(Linux) ports. Default is `::/0`. Subnets in [default VPC](https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc.html) do not have [IPv6 CIDR blocks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-ipv6-addresses.html) associated. Specify `::1/128` to block all inbound IPv6 access.
- `allowRDPport` (Windows) : allow inbound RDP. Option is not related to [Fleet Manager Remote Desktop](https://aws.amazon.com/blogs/mt/console-based-access-to-windows-instances-using-aws-systems-manager-fleet-manager/) access. Default is `No`
- `allowSSHport` (Linux) : allow inbound SSH. Option is not related to [EC2 Instance Connect](https://aws.amazon.com/blogs/compute/new-using-amazon-ec2-instance-connect-for-ssh-access-to-your-ec2-instances/) access. Default is `No`
- `installWebmin` (some Linux OS) : install [Webmin](https://webmin.com/) web-based system administration tool. Default is `No`

#### Web Server

- `allowWebServerPorts` : allow inbound HTTP/HTTPS to EC2 instance. HTTP is required to install valid [DCV certificate](#tls-certificate). *Template does not install web server*

### CloudFront

- `enableCloudFront`: [create](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-creating-console.html) a [Amazon CloudFront](https://aws.amazon.com/cloudfront/) distribution to your EC2 instance. Associated charges are listed on [Amazon CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/) page. Default is `No`
- `originType`: either `EC2` [custom origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html#concept_CustomOrigin) or `VPC origin`. Most [AWS Regions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html#vpc-origins-supported-regions) support [VPC Origins](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-cloudfront-virtual-private-cloud-vpc-origins-shield-your-web-applications-from-public-internet/), which allow CloudFront to deliver content even if your EC2 instance is in a VPC private subnet. Enable `assignStaticIP` if using `EC2` origin. Default is `EC2`
- `cfCertificateArn`: [ARN](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html) of [ACM certificate](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html) in us-east-1 Region to associate with CloudFront distribution. You can [request](https://docs.aws.amazon.com/acm/latest/userguide/acm-public-certificates.html) a public certificate from [AWS Certificate Manager](https://aws.amazon.com/certificate-manager/) at [no additional charge](https://aws.amazon.com/certificate-manager/pricing/). Leave blank not to associate a certificate
- `cfMinimumProtocolVersion`: viewer connection [security policy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/secure-connections-supported-viewer-protocols-ciphers.html). Default is `TLSv1.3_2025`. Requires certificate association
- `cfAliases`: [alternate domain name](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/CNAMEs.html) (also known as a CNAME) in lowercase. You will need to create CNAME or A alias DNS records to [route traffic](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-to-cloudfront-distribution.html) to your CloudFront distribution using your domain name. Requires certificate association 

#### EBS

- `volumeSize` : EBS root volume size in GiB
- `volumeType` : `gp2` or `gp3` [general purpose](https://aws.amazon.com/ebs/general-purpose/) EBS type. Default is `gp3`

#### Backup

- `enableBackup` : EC2 data protection with [AWS Backup](https://aws.amazon.com/backup/). Associated charges are listed on [AWS Backup pricing](https://aws.amazon.com/backup/pricing) page. Default is `No`
- `scheduleExpression` : start time of backup using [CRON expression](https://en.wikipedia.org/wiki/Cron#CRON_expression). Default is 1 am daily
- `scheduleExpressionTimezone` : timezone in which the schedule expression is set. Default is `Etc/UTC`
- `deleteAfterDays` :  number of days after backup creation that a recovery point is deleted. Default is `35`

*Verify AWS Backup [Region availability](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) before enabling this service.*

#### AWS Global Accelerator (AGA)

- `enableAGA` : deploy [AWS Global Accelerator (AGA)](https://aws.amazon.com/global-accelerator/) network accelerator, which can optimize streaming traffic especially when connecting over long distances or over unreliable networks. You can use the [AWS Global Accelerator Speed Comparison Tool](https://speedtest.globalaccelerator.aws) to see the performance difference when transferring data using Global Accelerator. Associated charges are listed on [AWS Global Accelerator pricing](https://aws.amazon.com/global-accelerator/pricing/) page. Default is `No`

*Verify AGA [Region and Availability Zone (AZ) availability](https://docs.aws.amazon.com/global-accelerator/latest/dg/preserve-client-ip-address.regions.html) before enabling this service.*

#### Others

- `installDocker` : install [Docker Engine](https://docs.docker.com/engine/) (also known as Docker CE) from [Docker repository](https://download.docker.com/) or Linux OS package repository. On Linux, [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/index.html) will be installed and configured if NVIDIA driver install option is selected. On [Windows](https://docs.docker.com/engine/install/binaries/#install-server-and-client-binaries-on-windows), you can run Windows containers in [process isolation](https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/hyperv-container#process-isolation) mode. Default is `Yes` for Linux OSs

*Docker Engine is not [Docker Desktop](https://docs.docker.com/desktop/). Docker on Linux will use `172.17.0.0/16` subnet.*

- `enableR53acmeSupport`: grant EC2 instance IAM permission for [ACME clients](https://letsencrypt.org/docs/client-options/) such as [Certbot](https://certbot.eff.org/) to use [DNS-01 challenge](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge) with your [Amazon Route 53](https://aws.amazon.com/route53/) [public hosted zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/AboutHZWorkingWith.html) to obtain free HTTPS/TLS certificates. For security reasons, DNS record access is restricted to **_acme-challenge.\*** TXT records using [resource record set permissions](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-permissions.html). Default is `Yes`

*Route 53 must be [configured](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring.html) as DNS service for your domain.*

Continue **Next** with [Configure stack options](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-add-tags.html), [Review Stack](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-using-console-create-stack-review.html), and click **Submit** to launch your stack.

It may take more than 15 minutes to provision the EC2 instance. After your stack has been successfully created, its status changes to **CREATE_COMPLETE**.

## CloudFormation Outputs and Exports

The following URLs are available in **Outputs** section

- `DCVUrl` : DCV [web browser client](https://docs.aws.amazon.com/dcv/latest/userguide/client-web.html) and [native client](https://docs.aws.amazon.com/dcv/latest/userguide/client.html) URLs. Native clients can be downloaded from [https://www.amazondcv.com/](https://www.amazondcv.com/). Login as the user specified in *Description* field. Default password is `EC2instanceID` value
- `EC2console` : EC2 Console URL link to manage EC2 instance
- `EC2iamRole` : EC2 [IAM role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html) URL link to manage permission
- `EC2instanceID`: EC2 instance ID
- `EC2instanceConnect`* (if available, Linux) : [EC2 Instance Connect](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-methods.html) URL link. Functionality is available under [certain conditions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-eic.html)
- `EC2serialConsole` (Linux): [EC2 Serial Console](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-serial-console.html) URL. Functionality is available under [certain conditions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-serial-console-prerequisites.html)
- `RDPconnect` (Windows) : in-browser [Fleet Manager Remote Desktop](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-rdp-fleet-manager.html) URL link. Use this to update DCV server
- `SSMsessionManager`* : [SSM Session Manager](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-with-systems-manager-session-manager.html) URL. You can use this to set a strong DCV login user password. Password change command is in *Description* field

\* *SSM session manager and EC2 Instance Connect are primarily for remote terminal administration purposes. For best user experience, connect directly to DCV server using [native clients](#dcv-clients).*

If `installReverseProxy` is `Yes`

- `DCVhttpsUrl` : DCV HTTPS reverse proxy URLs

*Reverse proxy does not support QUIC and may not provide optimal user experience*

If `installWebmin` is `Yes`

- `WebminUrl` : [Webmin](https://webmin.com/) URL. Login as the user specified in *Description* field. Default password is `EC2instanceID` value

If `enableAGA` is `Yes`

- `DCVagaUrl` :  DCV URLs through Global Accelerator
- `AGAconsole` : Global Accelerator console URL link
- `AGAipv4Addresses` : IPv4 addresses

*When [connecting](https://docs.aws.amazon.com/dcv/latest/userguide/using-connecting.html) to AGA using native [Windows](https://docs.aws.amazon.com/dcv/latest/userguide/using-connecting-win.html), [Linux](https://docs.aws.amazon.com/dcv/latest/userguide/using-connecting-linux.html) or [macOS](https://docs.aws.amazon.com/dcv/latest/userguide/using-connecting-mac.html) clients, you may want to explicitly select WebSocket (TCP) protocol. QUIC (UDP) is only supported for direct client-server communication where there are no intermediate proxies, gateways, or load balancers.*

If `enableCloudFront` is `Yes`

- `CloudFrontConsole` : CloudFront console URL link. Some adjustment of your CloudFront distribution settings may be required.
- `CloudFrontUrl` : CloudFront distribution URL link, e.g. <https://d111111abcdef8.cloudfront.net>

The following are available as [CloudFormation Exports](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-exports.html)

- `<Stack Name>-IAMRole` : IAM role name
- `<Stack Name>-InstanceID` : EC2 instance ID
- `<Stack Name>-SecurityGroup` : Security group ID

## Using DCV

Refer to [DCV User Guide](https://docs.aws.amazon.com/dcv/latest/userguide/getting-started.html)

### DCV clients

Besides [web browser client](https://docs.aws.amazon.com/dcv/latest/userguide/using-connecting-browser-connect.html), DCV offers [Windows](https://docs.aws.amazon.com/dcv/latest/userguide/using-connecting-win.html), [Linux](https://docs.aws.amazon.com/dcv/latest/userguide/using-connecting-linux.html) and [macOS](https://docs.aws.amazon.com/dcv/latest/userguide/using-connecting-mac.html) native clients that support [additional features](https://docs.aws.amazon.com/dcv/latest/userguide/client-features.html) such as [QUIC UDP](https://docs.aws.amazon.com/dcv/latest/adminguide/disable-quic.html) transport protocol, [multi-channel audio](https://docs.aws.amazon.com/dcv/latest/adminguide/manage-audio.html), and [printer redirection](https://docs.aws.amazon.com/dcv/latest/userguide/using-print.html). Native clients can be download from [https://www.amazondcv.com/](https://www.amazondcv.com/).

### Remove web browser client

You can restrict DCV access to native clients only by removing web browser client. On Linux instances, remove `nice-dcv-web-viewer` package. On Windows instances, download [nice-dcv-server-x64-Release.msi](https://d1uj6qtbmh3dt5.cloudfront.net/nice-dcv-server-x64-Release.msi) and run the command *msiexec /i nice-dcv-server-x64-Release.msi REMOVE=webClient* from administrator command prompt.

### USB remotization

DCV supports [USB remotization](https://docs.aws.amazon.com/dcv/latest/adminguide/manage-usb-remote.html), allowing use of specialized USB devices, such as 3D pointing devices and two-factor authentication USB dongles, on Windows and Linux OSs. To use feature on a supported Linux server OS, run the command `sudo dcvusbdriverinstaller` and restart EC2 instance. Feature is for [installable Windows clients](https://docs.aws.amazon.com/dcv/latest/userguide/using-usb.html) only.

### TLS certificate

Amazon DCV server automatically generates a self-signed certificate. For Windows and some Linux OSs, the template will attempt to use [Posh-ACME](https://poshac.me/docs/latest/) (Windows) or [Certbot](https://certbot.eff.org/) (Linux) to request and [install](https://docs.aws.amazon.com/dcv/latest/adminguide/manage-cert.html) valid [Let's Encrypt IPv4 address certificate](https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability). This feature is only available if `displayPublicIP` is `Yes` and `allowWebServerPorts` allows HTTP.

IP address certificates are valid for 160 hours, just over six days, and Certbot/Posh-ACME will attempt to renew them before expiry. To ensure proper operation, use `assignStaticIP`to associate a static IPv4 address. Renewal on Windows is managed through [task scheduler](https://poshac.me/docs/v4/Tutorial/#task-scheduler-cron); do update the tasks' user credentials if you change administrator password.

DCV also support domain-validated certificates, including [AWS Certificate Manager](https://aws.amazon.com/certificate-manager/) (ACM) [exportable public certificates](https://aws.amazon.com/blogs/security/aws-certificate-manager-now-supports-exporting-public-certificates/). Refer to [DCV](https://docs.aws.amazon.com/dcv/latest/adminguide/manage-cert.html), [ACM](https://docs.aws.amazon.com/acm/latest/userguide/acm-exportable-certificates.html), [Certbot](https://eff-certbot.readthedocs.io/en/stable/) and [Posh-ACME](https://poshac.me/docs/latest/) documentation for more details.

### Secure centralized access

If you have a fleet of Amazon DCV servers, you can use [Amazon DCV Connection Gateway](https://docs.aws.amazon.com/dcv/latest/gw-admin/what-is-gw.html) to centralize access. Refer to blog [Getting started with managing NICE DCV sessions secured behind a NICE DCV Connection Gateway](https://aws.amazon.com/blogs/desktop-and-application-streaming/getting-started-with-managing-nice-dcv-sessions-secured-behind-a-nice-dcv-connection-gateway/) and [dcv-samples](https://github.com/aws-samples/dcv-samples) for more information.

Consider [Research and Engineering Studio on AWS (RES)](https://aws.amazon.com/hpc/res/) if you need to  manage secure cloud-based research and engineering environments, and [Amazon WorkSpaces Family](https://aws.amazon.com/workspaces-family/) if you are looking for a fully managed VDI (virtual desktop infrastructure) service.

## About Windows template

Default Windows AMI is now Windows Server 2025 English-Full-Base. You can retrieve SSM paths to other AMIs from [Parameter Store console](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-finding-public-parameters.html#paramstore-discover-public-console), [AWS CloudShell](https://aws.amazon.com/cloudshell/) or [AWS CLI](https://aws.amazon.com/cli/). Refer to [Query for the Latest Windows AMI Using Systems Manager Parameter Store](https://aws.amazon.com/blogs/mt/query-for-the-latest-windows-ami-using-systems-manager-parameter-store/) blog for more information.

### GPU Windows instances

The blog [Building a high-performance Windows workstation on AWS for graphics intensive applications](https://aws.amazon.com/blogs/compute/building-a-high-performance-windows-workstation-on-aws-for-graphics-intensive-applications/) walks through use of [Windows Server template](WIndowsServer-NICE-DCV.yaml) to provision and manage a GPU Windows instance.

Below shows steps to provision a G6 instance with NVIDIA GRID driver in Malaysia Region

<https://github.com/user-attachments/assets/b9d4419c-94d0-4696-a58e-29e7c0261f27>

For NVIDIA GPU instances, [CUDA® Toolkit](https://developer.nvidia.com/cuda-toolkit) and [cuDNN (CUDA® Deep Neural Network library)](https://developer.nvidia.com/cudnn) can be downloaded and installed from [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64&target_version=Server2022) and [https://developer.nvidia.com/cudnn-downloads](https://developer.nvidia.com/cudnn-downloads?target_os=Windows&target_arch=x86_64) respectively.

### Windows screen resolution

Template configures a default Windows screen resolution of 1920 by 1080. If you wish to modify resolution settings, refer to community article [Change Windows EC2 instance default screen resolution](https://repost.aws/articles/ARI3oOjo6OTmqmIoMBfGandg)

### Updating DCV server on Windows

To update DCV Server, connect via Fleet Manager Remote Desktop console using `RDPconnect` link and run `C:\Users\Administrator\update-DCV.cmd`

## About DLAMI template

`DLAMI-<OS>-NICE-DCV.yaml` [Ubuntu]("DLAMI-Ubuntu-NICE-DCV.yaml") and [Amazon Linux 2023]("DLAMI-AL2023-NICE-DCV.yaml") templates uses [AWS Deep Learning AMI (DLAMI)](https://aws.amazon.com/ai/machine-learning/amis/) to build a deep learning workstation.

### DLAMI options

There are two main AMI options:

- DLAMIs: preconfigured with  NVIDIA GPU driver, CUDA Toolkit, Docker with NVIDIA Container Toolkit, NVIDIA software, and optionally PyTorch or TensorFlow
  - *Refer to [Release notes for DLAMIs](https://docs.aws.amazon.com/dlami/latest/devguide/appendix-ami-release-notes.html) AMI specific release notes for supported EC2 instance types*
- Neuron DLAMIs: pre-installed with Neuron SDK, and support [AWS Trainium](https://aws.amazon.com/ai/machine-learning/trainium/) and [AWS Inferentia](https://aws.amazon.com/ai/machine-learning/inferentia/) instance types. Refer to [Neuron DLAMI User Guide](https://awsdocs-neuron.readthedocs-hosted.com/en/latest/dlami/index.html) for more information

Refer to [DLAMI Developer Guide](https://docs.aws.amazon.com/dlami/latest/devguide/using.html) for usage guidance. Consider [Amazon SageMaker](https://aws.amazon.com/sagemaker/) if you are looking for a fully managed experience.

### Demo

<https://github.com/user-attachments/assets/f38b557d-c72b-4ffa-99ae-0e9dc1b2cdc1>

## About Linux templates

### Login user name

The login user name depends on Linux distributions as follows:

- [AlmaLinux](AlmaLinux-NICE-DCV.yaml), [Amazon Linux 2](AmazonLinux2-NICE-DCV.yaml),  [Amazon Linux 2023](AmazonLinux2023-NICE-DCV.yaml), [CentOS Stream 9](CentOSstream9-NICE-DCV.yaml), [RHEL](RHEL-NICE-DCV.yaml), [SLES](SLES-NICE-DCV.yaml) : ec2-user
- [CentOS 7](CentOS7-NICE-DCV.yaml) : centos
- [CentOS Stream 8](CentOSstream8-NICE-DCV.yaml) : cloud-user
- [Debian](Debian-NICE-DCV.yaml) : admin
- [Kali Linux](KaliLinux-NICE-DCV.yaml) : kali
- [Rocky Linux](RockyLinux-NICE-DCV.yaml) : rocky
- [Ubuntu, Ubuntu Pro](Ubuntu-NICE-DCV.yaml) : ubuntu

### Multiple virtual sessions

To configure multiple virtual sessions, create additional user (e.g. `newuser`), append user name to `/opt/dcv/dcv-users.txt`, and set a strong password

```
DCVUSER=newuser

sudo useradd -m -s /bin/bash $DCVUSER
echo $DCVUSER | sudo tee -a /opt/dcv/dcv-users.txt
sudo passwd $DCVUSER
```

To verify that the virtual sessions have been created

```
sudo dcv list-sessions
```

### GPU instances

On [GPU EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html#nvidia-driver-instance-type) with GPU drivers [installed](https://docs.aws.amazon.com/dcv/latest/adminguide/setting-up-installing-linux-prereq.html#linux-prereq-gpu) (`*-with-NVIDIA-*`), DCV (`dcvagent`) can use GPU for hardware based video streaming encoding. Template [configures](https://docs.aws.amazon.com/dcv/latest/adminguide/setting-up-installing-linux-prereq.html#gpu-nvidia) Xorg console sessions direct access to GPU accelerated OpenGL graphics as illustrated in `nvidia-smi` screen shot below

<img alternate="DCV server on g4dn with NVIDA GRID drive" src="../images/nice-dcv-nvidia-grid-60fps.png">

### Display resolution and multi-screen support

There are limits to display resolution and multi-screen support for Xorg console sessions depending on `sessionType` option:

- `console`: one display of up to 4K resolution. You can [modify](https://docs.aws.amazon.com/dcv/latest/adminguide/setting-up-installing-linux-prereq.html#linux-prereq-nongpu) `/etc/X11/xorg.conf` to support other resolutions and more than one display
- Tesla driver (`console-with-NVIDIA_repo_Driver`, `console-with-NVIDIA_runfile_Driver`, `console-with-Ubuntu_repo_Driver`, `console-with_AmazonLinux_repo_Driver`) : one display of up to [2560x1600 resolution](https://docs.nvidia.com/datacenter/tesla/tesla-release-notes-580-65-06/index.html#virtualization)
- Gaming driver (`console-with-NVIDIA_Gaming_Driver`) : one display of up to [4K resolution](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html#nvidia-driver-types)
- GRID driver (`console-with-NVIDIA_GRID_Driver`) : four displays of up to [4K resolution](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html#nvidia-driver-types)

Select `console-(Xdcv)-with-NVIDIA*` or `virtual-with-NVIDIA-*` when using GPU primarily for compute workloads.

### Installing NVIDIA CUDA Toolkit and other software

[CUDA® Toolkit](https://developer.nvidia.com/cuda-toolkit) may be installed on GPU EC2 instances with the following `sessionType` options:

- `*-AmazonLinux_repo_*` : `sudo dnf install -y cuda-toolkit`
- `*-NVIDIA_repo_*`, `*-NVIDIA_GRID*`, `*-NVIDIA_Gaming*`, `*-NVIDIA_runfile*`, `*-Ubuntu_repo_*` : `sudo <packmgr_cli> install -y cuda-toolkit`
  - where  `<packmgr_cli>` is the OS package manager command-line tool, i.e.`apt` and `yum`/`dnf` for Ubuntu, and other Linux OSs respectively. *Refer to [CUDA documentation](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/#) for [installation options](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/#additional-package-manager-capabilities) and [post-installation actions](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/#post-installation-actions)*
  
  - Template adds access to other NVIDIA repository software such as [NVIDIA Fabric Manager](https://docs.nvidia.com/datacenter/tesla/fabric-manager-user-guide/index.html), [Data Center GPU Manager (DCGM)](https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/getting-started.html#installation), [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), [GPUDirect Storage](https://docs.nvidia.com/gpudirect-storage/overview-guide/index.html), [NCCL](https://docs.nvidia.com/deeplearning/nccl/install-guide/index.html#down) and [cuDNN](https://docs.nvidia.com/deeplearning/cudnn/installation/latest/linux.html#package-manager-network-installation). Refer to documentation links and below community articles for details

### Installing NVIDIA software

NVIDIA driver, CUDA Toolkit, NVIDIA Container Toolkit, Docker and other software installation/configuration scripts are available from the following [re:Post](https://repost.aws/) community articles:

- [Install NVIDIA GPU driver, CUDA toolkit, NVIDIA Container Toolkit on Amazon EC2 instances running Amazon Linux 2023 (AL2023)](https://repost.aws/articles/ARwfQMxiC-QMOgWykD9mco1w/install-nvidia-gpu-driver-cuda-toolkit-nvidia-container-toolkit-on-amazon-ec2-instances-running-amazon-linux-2023-al2023)
- [Install NVIDIA GPU driver, CUDA Toolkit, NVIDIA Container Toolkit on Amazon EC2 instances running Amazon Linux 2 (AL2)](https://repost.aws/articles/ARR29omO1-S5OfOPQKD904Jg/install-nvidia-gpu-driver-cuda-toolkit-nvidia-container-toolkit-on-amazon-ec2-instances-running-amazon-linux-2-al2)
- [Install NVIDIA GPU driver, CUDA Toolkit, NVIDIA Container Toolkit on Amazon EC2 instances running RHEL/Rocky Linux/AlmaLinux 8/9/10](https://repost.aws/articles/ARpmJcNiCtST2A3hrrM_4R4A/install-nvidia-gpu-driver-cuda-toolkit-nvidia-container-toolkit-on-amazon-ec2-instances-running-rhel-rocky-linux-almalinux-8-9-10)
- [Install NVIDIA GPU driver, CUDA Toolkit, NVIDIA Container Toolkit on Amazon EC2 instances running Ubuntu Linux](https://repost.aws/articles/ARWGxLArMBQ4y1MKoSHTq3gQ/install-nvidia-gpu-driver-cuda-toolkit-nvidia-container-toolkit-on-amazon-ec2-instances-running-ubuntu-linux)

Depending on use case, [DLAMI template](#about-dlami-template) may be a more better option.

### Updating DCV server on Linux

Use */home/{user name}/update-dcv* script to update DCV server.

### Troubleshooting

To troubleshoot any installation issue, you can view contents of the following log files

- `/var/log/cloud-init-output.log`
- `/var/log/install-cfn-helper.log`
- `/var/log/install-dcv.log`
- `/var/log/install-sw.log`
- if GPU driver install option is selected
  - `/var/log/install-gpu-driver.log`
  - `/var/log/nvidia-installer.log` (NVIDIA GRID, Gaming and Tesla driver)

## About EC2

### Restoring from backup

If you enable AWS Backup (`enableBackup`), you can restore your [EC2 instance](https://docs.aws.amazon.com/aws-backup/latest/devguide/restoring-ec2.html) from recovery points (backups) in your [backup vault](https://docs.aws.amazon.com/aws-backup/latest/devguide/vaults.html). The CloudFormation template creates an IAM role that grants AWS Backup permission to restore your backup. Role name can be located in your CoudFormation stack Resources section as the Physical ID value whose Logical ID value is `backupRestoreRole`

### Private subnet

The CloudFormation templates are designed to provision EC2 instances in [public subnet](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Scenario1.html). To use them for EC2 instances in [private subnets](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Scenario2.html) with internet connectivity, set `displayPublicIP` value to `No`.

### Local Zones

To use templates in [AWS Local Zones](https://aws.amazon.com/about-aws/global-infrastructure/localzones/), verify [available services features](https://aws.amazon.com/about-aws/global-infrastructure/localzones/features/) and adjust CloudFormation parameters accordingly. You may have to change `osVersion`, `instanceType` and `volumeType`, and set `assignStaticIP` to `No`.

### Securing

To secure your EC2 instance, you may want to

- Set a strong login user password
- Install a valid [TLS certificate](#tls-certificate)
- Remove [web browser client](#remove-web-browser-client) restricting access to [native clients](https://download.amazondcv.com/) only
- Restrict DCV/SSH/RDP/Webmin access to your IP address only (`ingressIPv4` and `ingressIPv6`)
- Linux: disable SSH access from public internet (`allowSSHport`)
  - Use [EC2 Instance Connect](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-methods.html#ec2-instance-connect-connecting-console) or [SSM Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html#start-ec2-console) for in-browser terminal access, or
  - Start a session using [AWS CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html#sessions-start-cli) or [SSH](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html#sessions-start-ssh) with [Session Manager plugin for the AWS CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)
- Windows: disallow RDP (`allowRDPport`) access from public internet.
  - Use [Fleet Manager Remote Desktop](https://aws.amazon.com/blogs/mt/console-based-access-to-windows-instances-using-aws-systems-manager-fleet-manager/) for in-browser RDP access.
- Use [AWS Backup](https://aws.amazon.com/blogs/aws/aws-backup-ec2-instances-efs-single-file-restore-and-cross-region-backup/) (`enableBackup`) data protection
  - Enable [AWS Backup Vault Lock](https://aws.amazon.com/blogs/storage/enhance-the-security-posture-of-your-backups-with-aws-backup-vault-lock/) to prevent backups from accidental or malicious deletion, and for [protection from ransomware](https://aws.amazon.com/blogs/security/updated-ebook-protecting-your-aws-environment-from-ransomware/).
  - If your [Region](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) does not support AWS Backup, you can setup automatic [EBS snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html) using [Amazon Data Lifecycle Manager](https://aws.amazon.com/blogs/storage/automating-amazon-ebs-snapshot-and-ami-management-using-amazon-dlm/).
- If hosting a website
  - Use [Amazon CloudFront](https://aws.amazon.com/cloudfront/) (`enableCloudFront`) with [VPC Origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html).
  - Consider CloudFront [flat-rate pricing plans](https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-flat-rate-pricing-plans-with-no-overages/) that combine CloudFront with multiple AWS services, and features [monthly price](https://aws.amazon.com/cloudfront/pricing/) with no overage charges regardless of whether your website goes viral or faces a DDoS attack
  - Additional inbound HTTP security groups with [AWS managed prefix list for Amazon CloudFront](https://aws.amazon.com/blogs/networking-and-content-delivery/limit-access-to-your-origins-using-the-aws-managed-prefix-list-for-amazon-cloudfront/) as source are created. Restrict EC2 HTTP and HTTPS inbound access to CloudFront only by removing public internet inbound (0.0.0.0/0) from security group.
  - Use [AWS WAF](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-awswaf.html) to protect your CloudFront distribution
- Enable [Amazon Inspector](https://aws.amazon.com/inspector/) to [scan EC2 instance](https://docs.aws.amazon.com/inspector/latest/user/scanning-ec2.html) for software vulnerabilities and unintended network exposure.
- Enable [Amazon GuardDuty](https://aws.amazon.com/guardduty/) security monitoring service with [Runtime Monitoring](https://docs.aws.amazon.com/guardduty/latest/ug/how-runtime-monitoring-works-ec2.html) and [Malware Protection for EC2](https://docs.aws.amazon.com/guardduty/latest/ug/malware-protection.html)

## Using Cloudwatch agent

[Amazon CloudWatch agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html) is installed in the EC2 instance, and enables collection of [EC2 system-level metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-collected-by-CloudWatch-agent.html) and [AWS X-Ray](https://aws.amazon.com/xray/) traces. The template configures agent to collect memory, disk, and some [GPU](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Solution-NVIDIA-GPU-On-EC2.html) (`*-with-NVIDIA-*`) utilization metrics. To collect other metrics, you can configure using [EC2 console](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-and-configure-cloudwatch-agent-using-ec2-console.html#install-and-configure-cw-agent-procedure) or manually as follows.

### Create agent configuration file

[Manually create](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html) agent configuration file or use [agent configuration file wizard](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-cloudwatch-agent-configuration-file-wizard.html):

- Linux:
  - `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard`

- Windows PowerShell:
  - `cd "C:\Program Files\Amazon\AmazonCloudWatchAgent"`
  - `.\amazon-cloudwatch-agent-config-wizard.exe`

### Start Cloudwatch agent

After `config.json` file is created, [start CloudWatch agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-commandline-fleet.html#start-CloudWatch-Agent-EC2-commands-fleet):

- Linux:
  - `sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json`

- Windows PowerShell:
  - `cd "C:\Program Files\Amazon\AmazonCloudWatchAgent"`
  - `.\amazon-cloudwatch-agent-ctl.ps1 -a fetch-config -m ec2 -c file:config.json`

Refer to [How do I install and configure the unified CloudWatch agent to push metrics and logs from my EC2 instance to CloudWatch?](https://repost.aws/knowledge-center/cloudwatch-push-metrics-unified-agent) for details. To collect GPU metrics, refer to [How do I send NVIDIA GPU metrics from my EC2 Linux instances to CloudWatch?](https://repost.aws/knowledge-center/send-ec2-nvidia-gpu-metrics-cloudwatch) and [Collect NVIDIA GPU metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-NVIDIA-GPU.html)

## Pricing

There is [no additional charge](https://aws.amazon.com/cloudformation/pricing/) for using AWS CloudFormation. You pay for AWS resources created using the template the same as if you had created them manually. You only pay for what you use, with no minimum fees and no required upfront commitments.

Where possible, template assigns all created resources with user-defined tags of key names `StackName` and `StackId`. You can [activate](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html) them as [cost-allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html) to track your AWS costs on a detailed level. Refer to [AWS Billing User Guide](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html) for more information.

## Clean Up

To remove created resources,

- [Disable](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_ChangingDisableAPITermination.html) EC2 instance termination protection (if enabled)
- [Delete](https://docs.aws.amazon.com/aws-backup/latest/devguide/deleting-backups.html) any recovery points in created backup vault (if enabled)
- [Delete](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-delete-stack.html) CloudFormation stack
