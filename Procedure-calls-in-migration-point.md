Cross-machine process migration happens when the process in origin node issues a `popcorn_migrate(int nid, void __user *uregs)` system call. In order to clearly express the relationship of different machines, we use the terms `origin (master)` for the machine node that initiates the migration, and the term `remote (slave)` for the destination nodes for a migration. 

_(Although people thought slave is kind of an offensive expression, the term remote sometimes would be confusing when describing something 'remote of remote'.)_

Okay, let's start at the very beginning: the `migrate` library call. In `popcorn-compile` project, we can see the definition of library function `migrate` or `check_migrate` in `lib/migration/src/migrate.c`. The `migrate` library call will call `__migrate_shim_internal`, which will get the register information and do the system call `SYS_sched_migrate (330)`. This will lead a trap to the kernel (we will describe it later), and after system call returns (a `back migration`), the library restores the program state and resumes process exection.

The popcorn kernel defines the syscall handler for vector 330 with `SYSCALL_DEFINE2(popcorn_migrate, int, nid, void __user *, uregs)`. It checks the node id and involves the process server routine `process_server_do_migration`

```
/* kernel/sched/core.c */
SYSCALL_DEFINE2(popcorn_migrate, int, nid, void __user *, uregs)
    call process_server_do_migration(current, nid, uregs)
        |
        V
        process_server_do_migration(struct task_struct *tsk, unsigned int dest_nid, void __user *uregs)
            /* verify if this is a forward migration */
            call __do_migration(tsk, dst_nid, uregs)
                |
                V
                __request_clone_remote()
                    prepare pcn msg request (exe_path, task info)  /* This involves the popcorn msg layer */
                    /* The following function actually sends a PCN_KMSG_TYPE_TASK_MIGRATE type message to process_server */
                    pcn_kmsg_post(PCN_KMSG_TYPE_TASK_MIGRATE, dst_nid, req, sizeof(*req));
                    
```