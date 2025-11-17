# Database

## Overview

We use Postgres for the database. The database is hosted on Railway.

## How to access the database

By default, the database is not public. If for some debugging reason you need to access the database from outside the VPN, you can follow the steps below.

### Step 1

Navigate to the database in Railway. Click on the "Settings" tab. Under Networking, Public Networking, click on "+ TCP Proxy" and add TCP Proxy: 5432.

### Step 2

Navigate to the "Database" tab and you can view the data.

### Step 3

Make sure to set the database back to private after you are done by deleting the TCP Proxy!!!
