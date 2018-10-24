```
__handle_mm_fault() (mm/memory.c)
 pgd = pgd_oofset(mm, address)
 p4d = p4d_alloc(mm, pgd, address)
 pud = pud_alloc(mm, p4d, address)
 pmd = pmd_alloc(mm, pud, address)
 handle_pte_fault(&vmf) (mm/memory.c)
 if distributed_process(current): 
   page_server_handle_pte_fault(vm) (kernel/popcorn/page_server.c)
     if(!current->at_remote): 
        __handle_localfault_at_origin(vmf) (kernel/popcorn/page_server.c)
         goto out;
     if(!pte_present(vmf->orig_pt)):
       __handle_localfault_at_remote(vmf) (kernel/popcorn/page_server.c)
       goto out;
     if ((vmf->vma->vm_flags & VM_WRITE) && fault_for_write(vmf->flags) && !pte_write(vmf->orig_pte)):
       __handle_localfault_at_remote(vmf) (kernel/popcorn/page_server.c)
       goto out;

__handle_localfault_at_remote()
  if (!pte_none(*vmf->pte) || !(page = vm_normal_page(vmf->vma, addr, *vmf->pte))):
    page = alloc_page_vma(CFP_HIGHUSER_MOVABLE, vmf->vma, addr)
  get_page(page)
  __fetch_page_from_origin(current, vmf->vma, addr, vmf->flags, page) 
   __request_remote_page(tsk, tsk->origin_nid, tsk->origin_pid, addr, fault_flags, ws->id, &rh)
      // sets up remote_page_request_t *req;
     pcn_kmsg_post(PCN_KMSG_TYPE_REMOTE_PAGE_REQUEST, from_nid, req, sizeof(*req))
  wait_at_station(ws)
  copy_to_user_page(vma, page, addr, paddr, rp->page, PAGE_SIZE)

__hade_localfault_at_origin->
page_server_get_userpage->
__handle_remotefault_at_origin->
__claim_local_page->__revoke_page_ownership->
__claim_remote_page->__revoke_page_ownership->
process_page_invalidate_request -> _do_invaidate_page -> __start_invalidation
```