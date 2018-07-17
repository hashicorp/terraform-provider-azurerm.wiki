# AzureRM Provider Coding Guidelines

July 16, 2018


Editors:
* [Junyi Yi](https://github.com/JunyiYi)

We adopt the style of [C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md) in this document. You can [read an explanation of the scope and structure of this Guide](#S-abstract) or just jump straight in:

* [In: Introduction](#S-introduction)
* [P: Philosophy](#S-philosophy)
* [SCH: Schema Definition](#S-schema)
* [CRUD: CRUD Methods](#S-crud)
* [TACC: Acceptance Test](#S-testacc)


## <a name="S-abstract"></a>Abstract

This document is a set of guidelines for authoring Terraform provider for Azure resources. The aim of this document is to help people to understand the underlying principles and write provider code more effectively.

Comments and suggestions for improvements are most welcome. We plan to modify and extend this document as our understanding improves.


## <a name="S-introduction"></a>In: Introduction


## <a name="S-philosophy"></a>P: Philosophy


## <a name="S-schema"></a>SCH: Schema Definition

A terraform schema is used to define the attributes together with the corresponding types which could be used by users in terraform HCL (typically `*.tf` files).

Schema definition summary:

* [SCH.1: Use unified definitions for `name`, `location`, `resource_group_name` and `tags`](#Rsch-common)

### <a name="Rsch-common"></a>SCH.1: Use unified definitions for `name`, `location`, `resource_group_name` and `tags`

##### Reason

It would be easier to maintain and less error-prone if all resources are using the same common schema definitions.

##### Example

Declare the `name` schema as:

```go
"name": {
    Type:         schema.TypeString,
    Required:     true,
    ForceNew:     true,
    ValidateFunc: validation.NoZeroValues,
},
```

Where [`validation.NoZeroValues`](https://github.com/hashicorp/terraform/blob/master/helper/validation/validation.go#L135) is a validation method provided by Terraform core.

##### Example

Declare the `location` schema as:

```go
"location": locationSchema(),
```

Where [`locationSchema`](https://github.com/terraform-providers/terraform-provider-azurerm/blob/master/azurerm/location.go#L9) is a helper method to create the location definition.

##### Example

Declare the `resource_group_name` schema as:

```go
"resource_group_name": resourceGroupNameSchema(),
```

Where [`resourceGroupNameSchema`](https://github.com/terraform-providers/terraform-provider-azurerm/blob/master/azurerm/resource_group_name.go#L11) is a helper method to create the resource group name definition.

##### Example

Declare the `tags` schema as:

```go
"tags": tagsSchema(),
```

Where [`tagsSchema`](https://github.com/terraform-providers/terraform-provider-azurerm/blob/master/azurerm/tags.go#L11) is a helper method to create the tags definition.

## <a name="S-crud"></a>CRUD: CRUD Methods

## <a name="S-testacc"></a>TACC: Acceptance Test

An acceptance test is used to make sure the whole end-to-end process works targeting the real Azure environment.

Acceptance test summary:

* [TACC.1: Separate test case and Terraform configuration to different functions](#Rtacc-sepconfig)
* [TACC.2: Always use random numbers and test location in configuration](#Rtacc-randnumloc)
* [TACC.3: Append more arguments after random number and location to configuration function](#Rtacc-customarg)

### <a name="Rtacc-sepconfig"></a>TACC.1: Separate test case and Terraform configuration to different functions

##### Reason

TBD

##### Example

```go
func TestAccAzureRMResourceGroup_basic(t *testing.T) {
}

func testAccAzureRMResourceGroup_basic(...) string {
    // Return Terraform configuration string
}
```

The function with test logic should be public and it accepts one argument of type `testing.T`. The configuration function must be private and it needs to return the configuration string which will be used by the public test case function (which is `TestAccAzureRMResourceGroup_basic` in this case).

### <a name="Rtacc-randnumloc"></a>TACC.2: Always use random numbers and test location in configuration

##### Reason

Azure has some limitation on resources with duplicated names. For example, Azure doesn't allow more than two storage accounts with the same name (even across subscriptions). To mitigate such kind of errors, always make sure your resources names are appended with a random number.

Some resources also have limitations on the region. And your test Terraform configuration should read the `"ARM_TEST_LOCATION"` environment variable. Fortunately you don't need to do it by yourself, we've provided a helper function called `testLocation()` to help with that.

##### Example

```go
func TestAccAzureRMStorageAccount_basic(t *testing.T) {
    ri := acctest.RandInt()
    config := testAccAzureRMStorageAccount_basic(ri, rs, location)
}

func testAccAzureRMSqlDatabase_basic(rInt int, location string) string {
    return fmt.Sprintf(`
resource "azurerm_resource_group" "test" {
  name     = "acctestRG-%d"
  location = "%s"
}

resource "azurerm_sql_server" "test" {
  name                = "acctestsqlserver%d"
  resource_group_name = "${azurerm_resource_group.test.name}"
  location            = "${azurerm_resource_group.test.location}"
  ...
}
`, rInt, location, rInt)
}
```

In this case, you have two resources to be tested, and the best practice is to reuse the random number here.

### <a name="Rtacc-customarg"></a>TACC.3: Append more arguments after random number and location to configuration function

##### Reason

TBD

##### Example

```go
func testAccAzureRMAppService_clientAffinity(rInt int, location string, clientAffinity bool) string {
}
```
