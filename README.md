# terraform-pc-alb-nlb

Terraform wrapper module for AWS Application Load Balancer (ALB) and Network Load Balancer (NLB).

## Usage

```hcl
module "alb" {
  source = "./terraform-pc-alb-nlb"

  name               = "my-alb"
  load_balancer_type = "application"
  internal           = false
  subnets            = ["subnet-abc123", "subnet-def456"]
  vpc_id             = "vpc-abc123"

  security_group_ingress_rules = {
    http = {
      from_port   = "80"
      to_port     = "80"
      ip_protocol = "tcp"
      cidr_ipv4   = "0.0.0.0/0"
    }
  }

  security_group_egress_rules = {
    all = {
      ip_protocol = "-1"
      cidr_ipv4   = "0.0.0.0/0"
    }
  }

  listeners = {
    http = {
      port     = 80
      protocol = "HTTP"
      forward = {
        target_group_key = "app"
      }
    }
  }

  target_groups = {
    app = {
      name        = "my-app-tg"
      protocol    = "HTTP"
      port        = 80
      target_type = "instance"
      target_id   = "i-0123456789abcdef0"
      health_check = {
        path                = "/health"
        healthy_threshold   = 2
        unhealthy_threshold = 3
      }
    }
  }

  tags = {
    Environment = "dev"
  }
}
```

## Requirements

| Name | Version |
|------|---------|
| terraform | >= 1.5.7 |
| aws | >= 6.28 |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| create | Controls if resources should be created | `bool` | `true` | no |
| region | Region where the resource(s) will be managed | `string` | `null` | no |
| tags | A map of tags to add to all resources | `map(string)` | `{}` | no |
| name | The name of the LB (max 32 chars, alphanumeric/hyphens) | `string` | `null` | no |
| name_prefix | Creates a unique name beginning with the specified prefix | `string` | `null` | no |
| load_balancer_type | Type of load balancer: `application`, `gateway`, or `network` | `string` | `"application"` | no |
| internal | If true, the LB will be internal | `bool` | `null` | no |
| subnets | List of subnet IDs to attach to the LB | `list(string)` | `null` | no |
| subnet_mapping | List of subnet mapping blocks | `list(object)` | `null` | no |
| ip_address_type | Type of IP addresses: `ipv4` or `dualstack` | `string` | `null` | no |
| ipam_pools | IPAM pools to use with the load balancer | `object` | `null` | no |
| security_groups | List of security group IDs to assign to the LB | `list(string)` | `[]` | no |
| access_logs | Access logging configuration | `object` | `null` | no |
| connection_logs | Connection logging configuration | `object` | `null` | no |
| health_check_logs | Health check logging configuration (ALB only) | `object` | `null` | no |
| idle_timeout | Connection idle timeout in seconds (ALB only) | `number` | `null` | no |
| client_keep_alive | Client keep alive value in seconds (60-604800) | `number` | `null` | no |
| enable_deletion_protection | Prevent deletion of the LB via AWS API | `bool` | `true` | no |
| enable_cross_zone_load_balancing | Enable cross-zone load balancing | `bool` | `true` | no |
| enable_http2 | Enable HTTP/2 (ALB only) | `bool` | `null` | no |
| enable_waf_fail_open | Allow WAF-enabled LB to route requests if WAF is unavailable | `bool` | `null` | no |
| enable_xff_client_port | Preserve source port in X-Forwarded-For header (ALB only) | `bool` | `null` | no |
| enable_tls_version_and_cipher_suite_headers | Add TLS headers to client request (ALB only) | `bool` | `null` | no |
| enable_zonal_shift | Whether zonal shift is enabled | `bool` | `null` | no |
| drop_invalid_header_fields | Remove invalid HTTP header fields (ALB only) | `bool` | `true` | no |
| preserve_host_header | Preserve Host header in HTTP request (ALB only) | `bool` | `null` | no |
| xff_header_processing_mode | How LB modifies X-Forwarded-For header: `append`, `preserve`, `remove` (ALB only) | `string` | `null` | no |
| desync_mitigation_mode | Handles HTTP desync risk: `monitor`, `defensive`, `strictest` | `string` | `null` | no |
| dns_record_client_routing_policy | Traffic distribution across AZs (NLB only) | `string` | `null` | no |
| enforce_security_group_inbound_rules_on_private_link_traffic | Enforce SG inbound rules for PrivateLink traffic (NLB only) | `string` | `null` | no |
| customer_owned_ipv4_pool | ID of the customer owned ipv4 pool | `string` | `null` | no |
| minimum_load_balancer_capacity | Minimum capacity for ALB or NLB | `object` | `null` | no |
| timeouts | Create, update, and delete timeout configurations | `object` | `null` | no |
| default_port | Default port used across listener and target group | `number` | `80` | no |
| default_protocol | Default protocol used across listener and target group | `string` | `"HTTP"` | no |
| listeners | Map of listener configurations to create | `map(object)` | `{}` | no |
| target_groups | Map of target group configurations to create | `map(object)` | `null` | no |
| additional_target_group_attachments | Map of additional target group attachments | `map(object)` | `null` | no |
| create_security_group | Determines if a security group is created | `bool` | `true` | no |
| security_group_name | Name to use on security group created | `string` | `null` | no |
| security_group_use_name_prefix | Use security_group_name as a prefix | `bool` | `true` | no |
| security_group_description | Description of the security group created | `string` | `null` | no |
| vpc_id | VPC ID where the security group will be created | `string` | `null` | no |
| security_group_ingress_rules | Security group ingress rules | `map(object)` | `null` | no |
| security_group_egress_rules | Security group egress rules | `map(object)` | `null` | no |
| security_group_tags | Additional tags for the security group | `map(string)` | `{}` | no |
| route53_records | Map of Route53 records to create | `map(object)` | `null` | no |
| associate_web_acl | Associate a WAF ACL with the load balancer | `bool` | `false` | no |
| web_acl_arn | WAF ACL ARN to associate with the load balancer | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| id | The ID and ARN of the load balancer |
| arn | The ARN of the load balancer |
| arn_suffix | ARN suffix for use with CloudWatch |
| dns_name | The DNS name of the load balancer |
| zone_id | The zone_id of the load balancer |
| listeners | Map of listeners created and their attributes |
| listener_rules | Map of listener rules created and their attributes |
| target_groups | Map of target groups created and their attributes |
| security_group_arn | ARN of the security group |
| security_group_id | ID of the security group |
| route53_records | The Route53 records created and attached to the load balancer |
