Welcome to the bigdeng wiki!

Comparisons of HBase DR replication options (HB 0.98)

<style type="text/css">
	table.tableizer-table {
		font-size: 12px;
		border: 1px solid #CCC; 
		font-family: Arial, Helvetica, sans-serif;
	} 
	.tableizer-table td {
		padding: 4px;
		margin: 3px;
		border: 1px solid #CCC;
	}
	.tableizer-table th {
		background-color: #104E8B; 
		color: #FFF;
		font-weight: bold;
	}
</style>
<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>1</th><th>snapshot/ExportSnapshot/restore_snapsot</th><th>export/distcp/import</th><th>copytable</th><th>replication</th><th>dual-write EL loader</th><th>disctcp</th><th>hot-hot loaders</th></tr></thead><tbody>
 <tr><td>incremental</td><td>no</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td><td>no</td><td>yes</td></tr>
 <tr><td>operation model</td><td>table</td><td>table</td><td>table</td><td>table</td><td>table</td><td>file</td><td>table</td></tr>
 <tr><td>server impact</td><td>low</td><td>high</td><td>high</td><td>low</td><td>low</td><td>low</td><td>low</td></tr>
 <tr><td>throughput</td><td>high</td><td>low</td><td>low</td><td>high</td><td>high</td><td>high</td><td>high</td></tr>
 <tr><td>latency</td><td>high</td><td>high</td><td>high</td><td>low</td><td>low</td><td>high</td><td>low</td></tr>
 <tr><td>on/off line</td><td>on</td><td>on</td><td>on</td><td>on</td><td>on</td><td>off</td><td>on</td></tr>
 <tr><td>missed edits</td><td>no</td><td>yes</td><td>yes</td><td>no</td><td>no</td><td>no</td><td>no</td></tr>
 <tr><td>create new tables</td><td>no</td><td>no</td><td>no</td><td>no</td><td>yes</td><td>yes</td><td>yes</td></tr>
 <tr><td>complexity</td><td>low</td><td>high</td><td>low</td><td>low</td><td>high</td><td>high</td><td>high</td></tr>
 <tr><td>recommendation</td><td>2</td><td>-1</td><td>0</td><td>4</td><td>4</td><td>0</td><td>4</td></tr>
</tbody></table>