Our network has been designed with a small-scale PC Café business in
mind, the purpose being to support a third space for guests to work from
or enjoy PC gaming. Our network consists of 1 router (2911), 3 switches
(2960), 6 pcs and 2 printers.

The network is divided into three main segments:

- A **guest network** for customers using rented PCs

- An **operations network**, separated into two VLANs:

  - Reception (customer check-in)

  - Sales (food and drink orders)

- A **back office network** for administrative use

**Network Topology Diagram + Logic**

<img src="./images/media/image1.jpeg"
style="width:5.69091in;height:3.16181in"
alt="A diagram of a computer network AI-generated content may be incorrect." />

The design of the network is quite simple; we have separated each
department from left to right with security in mind, only the devices at
the far left are intended for client use so we’ve put those all on one
switch to keep everything “public” in one place. The middle is for daily
operations, but they serve somewhat different purposes, so we set up 2
VLANs on switch 2 to keep everything separate. The back office handles
any administrative work, so we have isolated it to protect any sensitive
info.

We used /27 rather than /26 because it allows for more subnetting if
needed down the line, because /26 is the minimum to support the network
currently in place. By doing it this way it’s easier to configure more
subnets down the line than having to completely redo addressing for
current devices to fit new ranges. The ranges we used are from 0-31,
32-63, 64-95, 96-127, leaving ranges 128…255 for any future needs.

\*\* Specifics can be viewed in configuration tables below

**Configuration Tables**

Router Configuration Table:


| Department  | Interface | IP Address   | Subnet Mask     |
|-------------|-----------|--------------|-----------------|
| Guest       | G0/0      | 192.168.0.1  | 255.255.255.224 |
| Reception   | G0/1.10   | 192.168.0.33 | 255.255.255.224 |
| Sales       | G0/1.20   | 192.168.0.65 | 255.255.255.224 |
| Back Office | G0/2      | 192.168.0.96 | 255.255.255.224 |


Device Configuration Table:

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 15%" />
<col style="width: 17%" />
<col style="width: 16%" />
<col style="width: 19%" />
<col style="width: 16%" />
</colgroup>
<thead>
<tr>
<th><p>Switch</p></th>
<th><p>Device</p></th>
<th><p>Router</p>
<p>Interface</p></th>
<th><p>IP Address</p></th>
<th><p>Subnet Mask</p></th>
<th><p>Default Gateway</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>1</p></td>
<td><p>PC 1</p></td>
<td><p>G0/0</p></td>
<td><p>192.168.0.2</p></td>
<td><p>255.255.255.224</p></td>
<td><p>192.168.0.1</p></td>
</tr>
<tr>
<td><p>1</p></td>
<td><p>PC 2</p></td>
<td><p>G0/0</p></td>
<td><p>192.168.0.3</p></td>
<td><p>255.255.255.224</p></td>
<td><p>192.168.0.1</p></td>
</tr>
<tr>
<td><p>1</p></td>
<td><p>PC 3</p></td>
<td><p>G0/0</p></td>
<td><p>192.168.0.4</p></td>
<td><p>255.255.255.224</p></td>
<td><p>192.168.0.1</p></td>
</tr>
<tr>
<td><p>2</p></td>
<td><p>PC 4</p></td>
<td><p>G0/1.10</p></td>
<td><p>192.168.0.34</p></td>
<td><p>255.255.255.224</p></td>
<td><p>192.168.0.33</p></td>
</tr>
<tr>
<td><p>2</p></td>
<td><p>Printer 1</p></td>
<td><p>G0/1.10</p></td>
<td><p>192.168.0.35</p></td>
<td><p>255.255.255.224</p></td>
<td><p>192.168.0.33</p></td>
</tr>
<tr>
<td><p>2</p></td>
<td><p>PC 5</p></td>
<td><p>G0/1.20</p></td>
<td><p>192.168.0.66</p></td>
<td><p>255.255.255.224</p></td>
<td><p>192.168.0.65</p></td>
</tr>
<tr>
<td><p>3</p></td>
<td><p>PC 6</p></td>
<td><p>G0/2</p></td>
<td><p>192.168.0.97</p></td>
<td><p>255.255.255.224</p></td>
<td><p>192.168.0.96</p></td>
</tr>
<tr>
<td><p>3</p></td>
<td><p>Printer 2</p></td>
<td><p>G0/2</p></td>
<td><p>192.168.0.98</p></td>
<td><p>255.255.255.224</p></td>
<td><p>192.168.0.96</p></td>
</tr>
</tbody>
</table>

\*\* Router requires local login and enable password to be entered to
make any modifications!
