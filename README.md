provider "aws" {
    region = "us-east-1" # set your desired AWS region
}

resource "aws_instance" "example" {
    ami          = "ami-0b6d9d3d33ba97d99" # Specify an appropriate AMI ID
    instance_type = "t2.micro"
    subnet_id = "subnet-083624bd62e053541"
    key_name = "web keyserver"

}
