The machines sections describe each machine in the cluster. They accept a number 
of options.


## `box` (required)

Tells vagrant which base box to use. This is the only required option.


## `box_url`

Tells vagrant where to find the base box.


## `guest`

Values:
- `linux` (default)
- `windows`

Informs vagrant of the OS. In the case of windows, vagrant will use WinRM 
instead of SSH to communicate.


## `username`/`password`

Credentials for connecting to the VM.


## `ip`

Setting this adds a network adapter to the VM. Either specify a static IP or 
`dhcp` if you want a dynamic IP.


## `shares`

Network shares to add to the VM. By default the current directory is always 
added. Several shares can be specified. This is the format:

```ini
shares = host_folder -> guest_name
         host_folder2 -> guest_name2
```

