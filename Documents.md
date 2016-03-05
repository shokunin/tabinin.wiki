Tabinin is an example front end for the Nomad Docker ( and more! ) cluster/job manager.

![Top](https://raw.githubusercontent.com/shokunin/tabinin/master/docs/tabinin_top.png)
![All_Jobs](https://raw.githubusercontent.com/shokunin/tabinin/master/docs/jobs_all.png)
![Example_Job](https://raw.githubusercontent.com/shokunin/tabinin/master/docs/job_example.png)
![All_Nodes](https://raw.githubusercontent.com/shokunin/tabinin/master/docs/nodes_all.png)
![A_Node](https://raw.githubusercontent.com/shokunin/tabinin/master/docs/node2.png)

Simply run the tabinin job file on a nomad cluster like [this example](https://github.com/shokunin/puppet-docker-nomad)



```
job "tabinin" {
        datacenters = ["vagrant1"]
        constraint {
                attribute = "${attr.kernel.name}"
                value = "linux"
        }


	update {
		stagger = "10s"
		max_parallel = 1
	}

	group "tabinin" {
		count = 1
		restart {
			attempts = 10
			interval = "5m"
			delay = "25s"
			mode = "delay"
		}
		task "tabinin" {
			driver = "docker"
			config {
				image = "maguec/tabinin:latest"
				port_map {
					p_4000 = 4000
				}
			}
                        service {
                                name = "${TASKGROUP}"
                                tags = ["public-web-service"]
                                port = "p_4000"
                                check {
                                        name = "alive"
                                        type = "http"
					path = "/"
                                        interval = "10s"
                                        timeout = "2s"
                                }
                        }
                        env {
                          NOMAD_API = "http://172.16.3.101:4646"
                          NOMAD_CLUSTER = "vagrant"
                          CONSUL_CLUSTER = "vagrant"
                        }
			resources {
				cpu = 500 # 500 Mhz
				memory = 256 # 256MB
				network {
					mbits = 10
					port "p_4000" {
					}
				}
			}
			
		}
	}
}
```