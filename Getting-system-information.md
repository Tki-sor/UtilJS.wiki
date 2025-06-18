Want to get system information in kubejs? You can quickly get related info via `UtilJS.os`.

You can use the following methods:  
```Java  
public final String EOL;  
public String platform();  
public String arch();  
public List<Map<String, Object>> cpus();  
public long freemem();  
public long totalmem();  
public long uptime();  
public long systemUptime();  
public long systemTotalMem();  
public long systemFreeMem();  
public String version();  
public String type();  
public String release();  
public int availableParallelism();  
public String cpuName();  
```  

As for what you can do with this information, that depends on your creativity.

For example, a weapon that deals damage based on CPU core count?  
