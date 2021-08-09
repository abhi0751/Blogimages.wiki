<h1>Tutorial: Connect virtual networks with virtual network peering using the Azure portal</h1>

<p>You can connect virtual networks to each other with virtual network peering. These virtual networks can be in the same region or different regions (also known as Global VNet peering). Once virtual networks are peered, resources in both virtual networks can communicate with each other, with the same latency and bandwidth as if the resources were in the same virtual network. In this tutorial, you learn how to:</p>

<div class="checklist">
<ul>
	<li>Create two virtual networks</li>
	<li>Connect two virtual networks with a virtual network peering</li>
	<li>Deploy a virtual machine (VM) into each virtual network</li>
	<li>Communicate between VMs</li>
</ul>
</div>

<p>If you prefer, you can complete this tutorial using the&nbsp;<a href="https://docs.microsoft.com/en-us/azure/virtual-network/tutorial-connect-virtual-networks-cli">Azure CLI</a>&nbsp;or&nbsp;<a href="https://docs.microsoft.com/en-us/azure/virtual-network/tutorial-connect-virtual-networks-powershell">Azure PowerShell</a>.</p>

<h2>Prerequisites</h2>

<p>Before you begin, you need an Azure account with an active subscription. If you don&#39;t have one, you can&nbsp;<a href="https://azure.microsoft.com/free/?WT.mc_id=A261C142F">create an account for free</a>.</p>

<h2>Create virtual networks</h2>

<ol>
	<li>Sign in to the&nbsp;<a href="https://portal.azure.com/">Azure portal</a>.</li>
	<li>On the Azure portal, select&nbsp;<strong>+ Create a resource</strong>.</li>
	<li>Search for&nbsp;<strong>Virtual Network</strong>, and then select&nbsp;<strong>Create</strong>.<br><img alt="Screenshot of create a resource for virtual network." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/create-vnet.png" style="height:386px; width:799px" /></li>
	<li>On the&nbsp;<strong>Basics</strong>&nbsp;tab, enter or select the following information and accept the defaults for the remaining settings:
	<div class="table-scroll-wrapper">
	<table class="table">
		<caption>TABLE 1</caption>
		<thead>
			<tr>
				<th>Setting</th>
				<th>Value</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>Subscription</td>
				<td>Select your subscription.</td>
			</tr>
			<tr>
				<td>Resource group</td>
				<td>Select&nbsp;<strong>Create new</strong>&nbsp;and enter&nbsp;<em>myResourceGroup</em>.</td>
			</tr>
			<tr>
				<td>Region</td>
				<td>Select&nbsp;<strong>East US</strong>.</td>
			</tr>
			<tr>
				<td>Name</td>
				<td>myVirtualNetwork1</td>
			</tr>
		</tbody>
	</table>
	</div>
	<img alt="Screenshot of create virtual network basics tab." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/create-basic-tab.png" style="height:601px; width:802px" /></li>
	<li>On the&nbsp;<strong>IP Addresses</strong>&nbsp;tab, enter&nbsp;<em>10.0.0.0/16</em>&nbsp;for the&nbsp;<strong>Address Space</strong>&nbsp;field. Click the&nbsp;<strong>Add subnet</strong>&nbsp;button below and enter&nbsp;<em>Subnet1</em>&nbsp;for&nbsp;<strong>Subnet Name</strong>&nbsp;and&nbsp;<em>10.0.0.0/24</em>&nbsp;for the&nbsp;<strong>Subnet Address range</strong>.<img alt="Screenshot of create a virtual network IP addresses tab." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/ip-addresses-tab.png" style="height:626px; width:773px" /></li>
	<li>Select&nbsp;<strong>Review + create</strong>&nbsp;and then select&nbsp;<strong>Create</strong>.</li>
	<li>Repeat steps 1-5 again to create a second virtual network with the following settings:
	<div class="table-scroll-wrapper">
	<table class="table">
		<caption>TABLE 2</caption>
		<thead>
			<tr>
				<th>Setting</th>
				<th>Value</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>Name</td>
				<td>myVirtualNetwork2</td>
			</tr>
			<tr>
				<td>Address space</td>
				<td>10.1.0.0/16</td>
			</tr>
			<tr>
				<td>Resource group</td>
				<td>Select&nbsp;<strong>Use existing</strong>&nbsp;and then select&nbsp;<strong>myResourceGroup</strong>.</td>
			</tr>
			<tr>
				<td>Subnet name</td>
				<td>Subnet2</td>
			</tr>
			<tr>
				<td>Subnet address range</td>
				<td>10.1.0.0/24</td>
			</tr>
		</tbody>
	</table>
	</div>
	</li>
</ol>

<h2>Peer virtual networks</h2>

<ol>
	<li>In the search box at the top of the Azure portal, look for&nbsp;<em>myVirtualNetwork1</em>. When&nbsp;<strong>myVirtualNetwork1</strong>&nbsp;appears in the search results, select it.<img alt="Screenshot of searching for myVirtualNetwork1." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/search-vnet.png" style="height:342px; width:800px" /></li>
	<li>Select&nbsp;<strong>Peerings</strong>, under&nbsp;<strong>Settings</strong>, and then select&nbsp;<strong>+ Add</strong>, as shown in the following picture:<img alt="Screenshot of creating peerings for myVirtualNetwork1." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/create-peering.png" style="height:515px; width:799px" /></li>
	<li>Enter, or select, the following information, accept the defaults for the remaining settings, and then select&nbsp;<strong>Add</strong>.
	<div class="table-scroll-wrapper">
	<table class="table">
		<caption>TABLE 3</caption>
		<thead>
			<tr>
				<th>Setting</th>
				<th>Value</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>This virtual network - Peering link name</td>
				<td>Name of the peering from myVirtualNetwork1 to the remote virtual network.&nbsp;<em>myVirtualNetwork1-myVirtualNetwork2</em>&nbsp;is used for this connection.</td>
			</tr>
			<tr>
				<td>Remote virtual network - Peering link name</td>
				<td>Name of the peering from remote virtual network to myVirtualNetwork1.&nbsp;<em>myVirtualNetwork2-myVirtualNetwork1</em>&nbsp;is used for this connection.</td>
			</tr>
			<tr>
				<td>Subscription</td>
				<td>Select your subscription.</td>
			</tr>
			<tr>
				<td>Virtual network</td>
				<td>You can select a virtual network in the same region or in a different region. From the drop-down select&nbsp;<em>myVirtualNetwork2</em></td>
			</tr>
		</tbody>
	</table>
	</div>
	<a class="lightbox-enabled" href="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/peering-settings-bidirectional.png#lightbox"><img alt="Screenshot of virtual network peering configuration." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/peering-settings-bidirectional.png" style="height:608px; width:400px" /></a> The&nbsp;<strong>PEERING STATUS</strong>&nbsp;is&nbsp;<em>Connected</em>, as shown in the following picture: <img alt="Screenshot of virtual network peering connection status." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/peering-status-connected.png" style="height:235px; width:799px" /> If you don&#39;t see a&nbsp;<em>Connected</em>&nbsp;status, select the&nbsp;<strong>Refresh</strong>&nbsp;button.</li>
</ol>

<h2>Create virtual machines</h2>

<p>Create a VM in each virtual network so that you can test the communication between them.</p>

<h3>Create the first VM</h3>

<ol>
	<li>On the Azure portal, select&nbsp;<strong>+ Create a resource</strong>.</li>
	<li>Select&nbsp;<strong>Compute</strong>, and then&nbsp;<strong>Create</strong>&nbsp;under&nbsp;<em>Virtual machine</em>.<img alt="Screenshot of create a resource for virtual machines." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/create-vm.png" style="height:587px; width:799px" /></li>
	<li>Enter, or select, the following information on the&nbsp;<strong>Basics</strong>&nbsp;tab, accept the defaults for the remaining settings, and then select&nbsp;<strong>Create</strong>:
	<div class="table-scroll-wrapper">
	<table class="table">
		<caption>TABLE 4</caption>
		<thead>
			<tr>
				<th>Setting</th>
				<th>Value</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>Resource group</td>
				<td>Select&nbsp;<strong>Use existing</strong>&nbsp;and then select&nbsp;<strong>myResourceGroup</strong>.</td>
			</tr>
			<tr>
				<td>Name</td>
				<td>myVm1</td>
			</tr>
			<tr>
				<td>Location</td>
				<td>Select&nbsp;<strong>East US</strong>.</td>
			</tr>
			<tr>
				<td>Image</td>
				<td>Select an OS image. For this VM&nbsp;<em>Windows Server 2019 Datacenter - Gen1</em>&nbsp;is selected.</td>
			</tr>
			<tr>
				<td>Size</td>
				<td>Select a VM size. For this VM&nbsp;<em>Standard_D2s_v3</em>&nbsp;is selected.</td>
			</tr>
			<tr>
				<td>Username</td>
				<td>Enter a username. The username&nbsp;<em>azure</em>&nbsp;was chosen for this example.</td>
			</tr>
			<tr>
				<td>Password</td>
				<td>Enter a password of your choosing. The password must be at least 12 characters long and meet the&nbsp;<a href="https://docs.microsoft.com/en-us/azure/virtual-machines/windows/faq?toc=/azure/virtual-network/toc.json#what-are-the-password-requirements-when-creating-a-vm-">defined complexity requirements</a>.</td>
			</tr>
		</tbody>
	</table>
	</div>
	<a class="lightbox-enabled" href="https://docs.microsoft.com/en-us/azure/virtual-network/media/tutorial-connect-virtual-networks-portal/create-vm-basic-tab-expanded.png#lightbox"><img alt="Screenshot of virtual machine basic tab configuration." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/create-vm-basic-tab.png" style="height:649px; width:350px" /></a></li>
	<li>On the&nbsp;<strong>Networking</strong>&nbsp;tab, select the following values:
	<div class="table-scroll-wrapper">
	<table class="table">
		<caption>TABLE 5</caption>
		<thead>
			<tr>
				<th>Setting</th>
				<th>Value</th>
			</tr>
		</thead>
		<tbody>
			<tr>
				<td>Virtual network</td>
				<td>myVirtualNetwork1 - If it&#39;s not already selected, select&nbsp;<strong>Virtual network</strong>&nbsp;and then select&nbsp;<strong>myVirtualNetwork1</strong>.</td>
			</tr>
			<tr>
				<td>Subnet</td>
				<td>Subnet1 - If it&#39;s not already selected, select&nbsp;<strong>Subnet</strong>&nbsp;and then select&nbsp;<strong>Subnet1</strong>.</td>
			</tr>
			<tr>
				<td>Public inbound ports</td>
				<td><em>Allow selected ports</em></td>
			</tr>
			<tr>
				<td>Select inbound ports</td>
				<td><em>RDP (3389)</em></td>
			</tr>
		</tbody>
	</table>
	</div>
	<a class="lightbox-enabled" href="https://docs.microsoft.com/en-us/azure/virtual-network/media/tutorial-connect-virtual-networks-portal/create-vm-networking-tab-expanded.png#lightbox"><img alt="Screenshot of virtual machine networking tab configuration." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/create-vm-networking-tab.png" style="height:469px; width:350px" /></a></li>
	<li>Select the&nbsp;<strong>Review + Create</strong>&nbsp;and then&nbsp;<strong>Create</strong>&nbsp;to start the VM deployment.</li>
</ol>

<h3>Create the second VM</h3>

<p>Repeat steps 1-6 again to create a second virtual machine with the following changes:</p>

<div class="table-scroll-wrapper">
<table class="table">
	<caption>CREATE THE SECOND VM</caption>
	<thead>
		<tr>
			<th>Setting</th>
			<th>Value</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Name</td>
			<td>myVm2</td>
		</tr>
		<tr>
			<td>Virtual network</td>
			<td>myVirtualNetwork2</td>
		</tr>
	</tbody>
</table>
</div>

<p>The VMs take a few minutes to create. Do not continue with the remaining steps until both VMs are created.</p>

<div class="alert is-info">
<p>&nbsp;Note</p>
Azure provides an default outbound access IP for Azure Virtual Machines which aren&#39;t assigned a public IP address, or are in the backend pool of an internal Basic Azure Load Balancer. The default outbound access IP mechanism provides an outbound IP address that isn&#39;t configurable. The default outbound access IP is disabled when a public IP address is assigned to the virtual machine or the virtual machine is placed in the backend pool of a Standard Load Balancer with or without outbound rules. If a&nbsp;<a href="https://docs.microsoft.com/en-us/azure/virtual-network/nat-overview">Azure Virtual Network NAT</a>&nbsp;gateway resource is assigned to the subnet of the virtual machine, the default outbound access IP is disabled. For more information on outbound connections in Azure, see&nbsp;<a href="https://docs.microsoft.com/en-us/azure/load-balancer/load-balancer-outbound-connections">Using Source Network Address Translation (SNAT) for outbound connections</a>.</div>

<h2>Communicate between VMs</h2>

<ol>
	<li>In the search box at the top of the portal, look for&nbsp;<em>myVm1</em>. When&nbsp;<strong>myVm1</strong>&nbsp;appears in the search results, select it.<img alt="Screenshot of searching for myVm1." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/search-vm.png" style="height:361px; width:799px" /></li>
	<li>To connect to the virtual machine, select&nbsp;<strong>Connect</strong>&nbsp;and then select&nbsp;<strong>RDP</strong>&nbsp;from the drop-down. Select&nbsp;<strong>Download RDP file</strong>&nbsp;to download the remote desktop file.<img alt="Screenshot of connect to virtual machine button." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/connect-to-virtual-machine.png" style="height:388px; width:801px" /></li>
	<li>To connect to the VM, open the downloaded RDP file. If prompted, select&nbsp;<strong>Connect</strong>.<img alt="Screenshot of connection screen for remote desktop." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/rdp-connect.png" style="height:287px; width:542px" /></li>
	<li>Enter the user name and password you specified when creating the VM (you may need to select&nbsp;<strong>More choices</strong>, then&nbsp;<strong>Use a different account</strong>, to specify the credentials you entered when you created the VM), then select&nbsp;<strong>OK</strong>.<img alt="Screenshot of RDP credential screen." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/rdp-credentials.png" style="height:472px; width:456px" /></li>
	<li>You may receive a certificate warning during the sign-in process. Select&nbsp;<strong>Yes</strong>&nbsp;to continue with the connection.</li>
	<li>In a later step, ping is used to communicate with&nbsp;<em>myVm1</em>&nbsp;VM from the&nbsp;<em>myVm2</em>&nbsp;VM. Ping uses the Internet Control Message Protocol (ICMP), which is denied through the Windows Firewall, by default. On the&nbsp;<em>myVm1</em>&nbsp;VM, enable ICMP through the Windows firewall, so that you can ping this VM from&nbsp;<em>myVm2</em>&nbsp;in a later step, using PowerShell:
	<div class="codeHeader" id="code-try-0">PowerShellCopy
	<div class="align-items-center bottom-0 display-flex has-background-success has-text-success-invert is-transparent justify-content-center left-0 position-absolute right-0 successful-copy-alert top-0">&nbsp;</div>
	</div>

	<pre>
<code>New-NetFirewallRule &ndash;DisplayName &quot;Allow ICMPv4-In&quot; &ndash;Protocol ICMPv4
</code></pre>
	Though ping is used to communicate between VMs in this tutorial, allowing ICMP through the Windows Firewall for production deployments isn&#39;t recommended.</li>
	<li>To connect to the&nbsp;<em>myVm2</em>&nbsp;VM, enter the following command from a command prompt on the&nbsp;<em>myVm1</em>&nbsp;VM:
	<div class="codeHeader" id="code-try-1">Copy
	<div class="align-items-center bottom-0 display-flex has-background-success has-text-success-invert is-transparent justify-content-center left-0 position-absolute right-0 successful-copy-alert top-0">&nbsp;</div>
	</div>

	<pre>
<code>mstsc /v:10.1.0.4
</code></pre>
	</li>
	<li>Since you enabled ping on&nbsp;<em>myVm1</em>, you can now ping it by IP address:
	<div class="codeHeader" id="code-try-2">Copy
	<div class="align-items-center bottom-0 display-flex has-background-success has-text-success-invert is-transparent justify-content-center left-0 position-absolute right-0 successful-copy-alert top-0">&nbsp;</div>
	</div>

	<pre>
<code>ping 10.0.0.4
</code></pre>
	<img alt="Screenshot of myVM2 pinging myVM1." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/myvm2-ping-myvm1.png" style="height:282px; width:560px" /></li>
	<li>Disconnect your RDP sessions to both&nbsp;<em>myVm1</em>&nbsp;and&nbsp;<em>myVm2</em>.</li>
</ol>

<h2>Clean up resources</h2>

<p>When no longer needed, delete the resource group and all resources it contains:</p>

<ol>
	<li>Enter&nbsp;<em>myResourceGroup</em>&nbsp;in the&nbsp;<strong>Search</strong>&nbsp;box at the top of the portal. When you see&nbsp;<strong>myResourceGroup</strong>&nbsp;in the search results, select it.</li>
	<li>Select&nbsp;<strong>Delete resource group</strong>.</li>
	<li>Enter&nbsp;<em>myResourceGroup</em>&nbsp;for&nbsp;<strong>TYPE THE RESOURCE GROUP NAME:</strong>&nbsp;and select&nbsp;<strong>Delete</strong>.<img alt="Screenshot of delete resource group page." src="https://raw.githubusercontent.com/abhi0751/Blogimages/main/tutorial-connect-virtual-networks-portal/delete-resource-group.png" style="height:825px; width:584px" /></li>
</ol>
