The following describes how to create and configure an organization.

> An organization is a private space insdide the Application Server, where users, gateways, and applications are isolated.

## Getting started

Login as admin (default credentials are `admin`/`admin`) to Chripstack Application Server web interface (at `http://host:8080`) where `host` is the hostname or IP address on which AS is running.

![cs-as-home](uploads/cf31fd9ddc994e7b1a81479fdd184d3b/cs-as-home.png)

*N.B. by default, there is already one `Chrispstack` organization.

## Creating a new organization

From main page, select `Organizations` in top-left menu:

![cs-as-org-home](uploads/1a7a38a888610ce63384e51ab2b58d45/cs-as-org-home.png)

Then select `+ Create` (top-right corner), fill fields with relevant information and then select `Create organization` (bottom-right corner):

![cs-as-org-create](uploads/f5768e192c0147902be8fa3e37ab5dd8/cs-as-org-create.png)

Done! 
Newly created organization dashboard is now available:

![cs-as-org-iut-dashboard](uploads/592d079b2b481bfdc255d70f7dcc1240/cs-as-org-iut-dashboard.png)

## Removing an organization

`chirpstack` organization is no longer need, it can be removed.

In order to do so, navigate to organizations home page:

![cs-as-org-home2](uploads/475eba4675a9e708ada7c0db33697960/cs-as-org-home2.png)

Then select `Chirpstack` organization:

![cs-as-org-chirpstack-dashboard](uploads/da54e5c99953273ddc5d9ec2f97ca2a4/cs-as-org-chirpstack-dashboard.png)

And then select `Delete` (top-right corner):

![cs-as-org-home3](uploads/e26fe6896a1f8de1a732b5a138ab1e80/cs-as-org-home3.png)


## Creating users 

> First, each user have to be created globally, using using admin account
> Then, globally added users can be added to organizations

### Creating a new user (globally)

From Application Server main page, navigate to `All users` (top-left menu):

![cs-as-users-home](uploads/62e5b2e4b9d5669d5990bf1a7c03e2de/cs-as-users-home.png)

Then select 'Create' (top-right corner):

![cs-as-users-create](uploads/17d305851e535d9808efc46c2de46104/cs-as-users-create.png)


Finally, select `Create user` (bootom-right corner), done!

## Adding users to an organization

From Application Server main page, navigate to `Org. users` (bottom-left menu, having the correct organization selected):

![cs-as-org-iut-users](uploads/b891e62587c89927539d0206575b3aae/cs-as-org-iut-users.png)

Then select `Add` (upprt-right corner), and fill fields with relevant information:

![cs-as-org-iut-users-add](uploads/0806c49f4272cbfd6827eaa528989a46/cs-as-org-iut-users-add.png)

 select `Create user` (bootom-right corner), done!

![cs-as-org-iut-users-add-done](uploads/ec3427d158c4ef877cbdec06e80d9312/cs-as-org-iut-users-add-done.png)

Below is displayed the Application Server web interface when this user logs. As it is not configured as global admin, only organization (to which this user has been added) information is displayed:

![cs-as-org-login](uploads/1a77d8bed6dccde840fc918958892fc8/cs-as-org-login.png)