This information is best viewed in emacs org/outline mode so you can collapse and show subtrees, to do so open this file in emacs.
For every function call and conditional/loop statements, the number of asterisks is increased by one. An asterisk is removed for each returned function and at the end of a conditional block. I have noted file and page number of each interesting function call so it can be easily referenced.

Line numbers may not exactly match current file in merge branch, but it should be close

* [__do_page_fault](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/arch/x86/mm/fault.c#1216)
* `*` if (distributed_remote_process(tsk) && (!vma || vma->vm_start > address) && (vma_server_fetch_vma(tsk, address) == 0)
* `**` vma = find_vma(mm, address)
* `*` fault = [handle_mm_fault](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/mm/memory.c#4298)(vma, address, flags) 
* `**` if is_vm_hugetlb_page(vma)
* `***` ret = hugetlb_fault(vma->vm_mm, vma, address, flags)
* `**` else
* `***` ret = [__handle_mm_fault](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/mm/memory.c#4209)(vma, address, flags)
* `****` // packs vmf structure, allocates/sets pgd, p4d, pud, & pmd
* `****` return [handle_pte_fault](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/mm/memory.c#3947)(&vmf)
* `*****` if pmd_none(*vmf->pmd)
* `******` vmf->pte = NULL // leave __pte_alloc() until later because if vm_opt->fault may want to allocate huge page and if we expose page table for an instant it will be difficult to retract from concurrent faults/rmap lookups
* `*****` else
* `******` if pmg_devmap_trans_unstable(vmf->pmd) return 0
* `******` // a regular pmd is establesd and it cant morph into a huge pmd
* `******` // b/c we hold the mmap_sem read mode and khugepaged takes it in write mode
* `******` // so now it's safe to run pte_offset_map()
* `******` vmf->pte = pte_offset_map(vmf->pmd, vmf->address)
* `******` vmf->orig_pte *vmf->pte
* `******` barrier()
* `******` if pte_none(vmf->orig_pte)
* `*******` pte_unmap(vmf->pte)
* `*******` vmf->pte = NULL
* `*****` if distributed_process(current)
* `******` int ret = [page_server_handle_pte_fault](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1863)(vmf)
* `*******` // what folllows in this subtree is all popcorn-specific
* `*******` if !current->at_remote
* `********` return [__handle_localfault_at_origin](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1757)(vmf)
* `******* ` if pte_none(vmf->orig_pte) && (vmf->vma->vm->flags & VM_EXEC)
* `********` return VM_FAULT_CONTINUE
* `******* ` if pte_none(vmf->orig_pte) && (!vma_is_anonymous(vmf->vma) && ((vmf->vma->vm_flags & (VM_WRITE | VM_SHARED)) == 0))
* `********` return VM_FAULT_CONTINUE
* `*******` if (!pte_present(vmf->orig_pte)) || (vmf->vma->vm_flags & VM_WRITE) && fault_for_write(vmf->flags) && !pte_write(vmf->orig_pte)
* `********` return [__handle_localfault_at_remote](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1607)(vmf)
* `*********` if (!pte_same(*vmf->pte, vmf->orig_pte))
* `**********` return 0 // fault already handeled
* `*********` fh = __start_fault_handling(current, addr, vmf->flags, ptl, &leader)
* `*********` if (!leader) return fh->ret; 
* `*********` if pte_none(*vmf->pte) || !(page = vm_normal_page(vmf->vma, addr, *vmf->pte))
* `**********` page = alloc_page_vma(GFP_HIGHUSER_MOVABLE, vmf->vma, addr)
* `**********` BUG_ON(!page)
* `**********` populated = true
* `*********` get_page(page)
* `*********` rp = [__fetch_page_from_origin](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1050)(current, vmf->vma, addr, vmf->flags, page)
* `**********` [__request_remote_page](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1011)(tsk, tsk->origin_nid, tsk->origin_pid, addr, fault_flags, ws->id, &rh);
* `***********` // sets up popcorn kmsg in remote_page_request_t *req; object
* `***********` pcn_kmsg_post(PCN_KMSG_TYPE_REMOTE_PAGE_REQUEST, from_nid, req, sizeof(*req));
* `***********` return 0
* `**********` rp = [wait_at_station](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/wait_station.c#59)(ws); // rp will containt remote_page_response_t
* `***********` // waits for completion or timeout
* `**********` if (rp->result == 0)
* `***********` paddr = kmap(page)
* `***********` copy_to_user_page(....)
* `***********` __SetPageUptodate(page)
* `***********` return rp
* `*********` if rp->result == VM_FAULT_CONTINUE
* `**********` BUG_ON(populated)
* `**********` entry = pte_make_valid(*vmf->pte);
* `**********` mkwrite, mkdirty, wrprotect, mkyoung, update_mmu_cache as needed
* `*********` else
* `**********` if (populated) alloc_set_pte(vmf, memcg, page)
* `**********` else __make_pte(valid(vmf->vma->vm_mm, vmf->vma, addr, vmf->flags, vmf->pte)
* `*********` SetPageDistributed(vmf->vma->vm_mm, addr)
* `*********` set_page_owner(my_nid, vmf->vma->vm_mm, addr);
* `*********` put_page(page)
* `*********` return 0
* `*******` return 0
* `******` // retry/backoff as needed
* `******` if ret != VM_FAULT_CONTINUE return ret;
* `*****` // .. what follows is the code that handles normal/local page faults
* `**` return ret


On reception of PCN_KMSG_TYPE_REMOTE_PAGE_REQUEST,

* `*` [process_remote_page_request](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1433)(work)
* `**` // unpacks response into 	remote_page_response_t *res;
* `**` tsk = __get_task_struct(req->remote_pid);
* `**` mm = get_task_mm(tsk);
* `**` vma = find_vma(mm, req->addr);
* `**` if (tsk->at_remote) 
* `***` res->result = [__handle_remotefault_at_remote](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1236)(tsk, mm, vma, req, res); // sets up remote_page_response
* `**` else
* `***` res->result = [__handle_remotefault_at_origin](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1311)(tsk, mm, vma, req, res); // sets up remote_page_response
* `****` pte = __get_pte_at_alloc(mm, vma, addr, &pmd, &ptl)
* `****` if (pte_none(*pte))
* `*****` ret = handle_pte_fault_origin(mm, vma, addr, pte, pmd, fault_flags)
* `*****` if ret & VM_FAULT_RETRY: return VM_FAULT_RETRY
* `****` fh = __start_fault_handling(tsk, addr, fault_flags, ptl, &leader)
* `****` if (!fh) return VM_FAULT_RETRY // indicates same page is handled  @ origin and might cause this node to be recursively blocked
* `****` page = get_normal_page(vma, addr, pte)
* `****` BUG_ON(!page)
* `****` if (leader)
* `*****` if test_page_owner(from_nid, mm, addr)
* `******` [__claim_local_page](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1151)(tsk, addr, my_nid);
* `*******` // for each popcorn node, revoke page ownership as needed
* `********` [__revoke_page_ownership](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#919)(tsk, nid, pid, addr, ws->id);
* `*********` // sets up and sends PCN_KMSG_TYPE_PAGE_INVALIDATE_REQUEST
* `*******` wait_at_station(ws);
* `******` BUG_ON(fault_for_read(fault_flags) && "Read fault from owner??")
* `*****` else
* `******` if !page_is_mine(mm, addr)
* `*******` [__claim_remote_page](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1077)(tsk, addr, from_nid)
* `********` // for each active note, it requests or revokes page ownership as needed
* `********` if (from-- == 0) 
* `*********` [__request_remote_page](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1011)(tsk, nid, pid, addr, fault_flags, ws->id, &rh);
* `**********` // sets up and sends PCN_KMSG_TYPE_REMOTE_PAGE_REQUEST,
* `********` else if (fault_for_write(fault_flags)
* `*********` [__revoke_page_ownership](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#919)(tsk, nid, pid, addr, ws->id);
* `**********` // sets up and sends PCN_KMSG_TYPE_PAGE_INVALIDATE_REQUEST
* `********` else if fault_for_write(fault_flags)
* `********` rp = wait_at_station(ws);
* `********` copy_to_user_page(vma, page, addr, paddr, rp->page, PAGE_SIZE)
* `******` else
* `*******` [__claim_local_page](https://github.com/ssrg-vt/popcorn-kernel/blob/merge/kernel/popcorn/page_server.c#1151)(tsk, addr, my_nid);
* `*****` SetPageDistributed(mm, addr);
* `*****` set_page_owner(from_nid, mm, addr);
* `*****` // also set/clear page owner, make pte invalid/valid, wrprotect, update_mmu_cache -- as needed
* `****` return grant ? VM_FAULT_CONTINUE : 0;
* `**` // packs up res message
* `**` pcn_kmsg_post(res_type, from_nid, res, res_size); // sends response
