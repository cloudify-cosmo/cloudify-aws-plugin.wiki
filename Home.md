### Welcome to the cloudify-aws-plugin wiki!

The Cloudify AWS Plugin gives you the ability to orchestrate your AWS resources using Cloudify.

Currently only the EC2 resources Instance, Security Group, Key Pair, and Elastic IP are supported. But this list will continue to grow.

## Plugin Requirements:
* Python 2.7

### Importing the Plugin
To use this plugin, start by importing the node types file:

    imports:
        - https://raw.githubusercontent.com/cloudify-cosmo/cloudify-aws-plugin/master/plugin.yaml

# Types

## cloudify.aws.nodes.Instance
* derived_from: cloudify.nodes.Compute
* properties:
  * use_external_resource: Boolean value whether to use an existing resource, whose ID is specified in resource_id.
  * resource_id: The resource_id if known (usually only if using existing resource).
  * ami_image_id: **required** The AMI Image ID of the base image that you want to create and instance from.
  * instance_type: **required** The instance type, usually a size, specified in [boto.ec2.connection.EC2Connection.run_instances] (http://boto.readthedocs.org/en/latest/ref/ec2.html#boto.ec2.connection.EC2Connection.run_instances)

  * attributes: key-value parameters as described in: [boto.ec2.connecton.EC2Connection.run_instances](http://boto.readthedocs.org/en/latest/ref/ec2.html#boto.ec2.connection.EC2Connection.run_instances)
* interfaces:
  * cloudify.interfaces.lifecycle:
    * create: implementation: cloudify-aws-plugin.ec2.instance.run
    * start: implementation: cloudify-aws-plugin.ec2.instance.start
    * stop: implementation: cloudify-aws-plugin.ec2.instance.stop
    * delete: implementation: cloudify-aws-plugin.ec2.instance.terminate
  * interfaces: cloudify.interfaces.validation:
    * creation: implementation: cloudify-aws-plugin.ec2.instance.creation_validation
