# Terraform AWS EC2 project

# Terraform-project
# provider.tf
terraform {
  required_providers {
    aws = {

    }
  }
}
provider "aws" {
    region = "ap-south-1"
  
}

# variable.tf

variable "instance_type" {
    default = "t2.micro"
  
}
variable "ami" {
    default = "ami-0d176f79571d18a8f"
  
}
variable "region" {
    default = "ap-south-1"
    type = string
  
}

# vpc.tf
resource "aws_vpc" "myvpc" {
    cidr_block = "10.0.0.0/16"
  
}


# subnet.tf
resource "aws_subnet" "sub1" {
    cidr_block = "10.0.1.0/24"
    vpc_id = aws_vpc.myvpc.id
    availability_zone = "ap-south-1a"
  
}

# Ec2.tf
resource "aws_instance" "myec2" {
    instance_type = var.instance_type
    ami = var.ami
    tags = { Name = "myec2"}
  
}

# output.tf
output "instance_public_ip" {
    value = aws_instance.myec2.public_ip
  
}
# Then run this terraform code
terraform init
terraform plan
terraform apply
