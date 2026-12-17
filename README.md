# cluster_hpc

Rol de Ansible para desplegar un clúster con:
- LDAP (servidor y cliente en `compute-0-0`, clientes en `compute-0-1` a `compute-0-3`)
- NFS (exportación de `/home` desde `compute-0-0`) y `autofs` en los clientes
- Slurm y Munge (`compute-0-0` como controlador y `compute-0-1` a `compute-0-3` integrados en la partición)
- Environment Modules en todos los nodos
