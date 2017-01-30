Here are some SQL scripts that *dramatically* improve db performance.

### Constraints and Indexes

```sql

ALTER TABLE "public"."activity_detail" DROP CONSTRAINT "activity_detail_activity_id_fkey";
ALTER TABLE "public"."authorization_group_user" DROP CONSTRAINT "authorization_group_user_authorization_group_id_fkey";
ALTER TABLE "public"."authorization_group_user" DROP CONSTRAINT "authorization_group_user_user_id_fkey";
ALTER TABLE "public"."dashboard" DROP CONSTRAINT "dashboard_user_id_fkey";
ALTER TABLE "public"."group" DROP CONSTRAINT "group_revision_id_fkey";
ALTER TABLE "public"."group_extra" DROP CONSTRAINT "group_extra_group_id_fkey";
ALTER TABLE "public"."group_extra" DROP CONSTRAINT "group_extra_revision_id_fkey";
ALTER TABLE "public"."group_extra_revision" DROP CONSTRAINT "group_extra_revision_continuity_id_fkey";
ALTER TABLE "public"."group_extra_revision" DROP CONSTRAINT "group_extra_revision_group_id_fkey";
ALTER TABLE "public"."group_extra_revision" DROP CONSTRAINT "group_extra_revision_revision_id_fkey";
ALTER TABLE "public"."group_revision" DROP CONSTRAINT "group_revision_continuity_id_fkey";
ALTER TABLE "public"."group_revision" DROP CONSTRAINT "group_revision_revision_id_fkey";
ALTER TABLE "public"."harvest_gather_error" DROP CONSTRAINT "harvest_gather_error_harvest_job_id_fkey";
ALTER TABLE "public"."harvest_job" DROP CONSTRAINT "harvest_job_source_id_fkey";
ALTER TABLE "public"."harvest_object" DROP CONSTRAINT "harvest_object_harvest_job_id_fkey";
ALTER TABLE "public"."harvest_object" DROP CONSTRAINT "harvest_object_harvest_source_id_fkey";
ALTER TABLE "public"."harvest_object_error" DROP CONSTRAINT "harvest_object_error_harvest_object_id_fkey";
ALTER TABLE "public"."harvest_object_extra" DROP CONSTRAINT "harvest_object_extra_harvest_object_id_fkey";
ALTER TABLE "public"."member" DROP CONSTRAINT "member_group_id_fkey";
ALTER TABLE "public"."member" DROP CONSTRAINT "member_revision_id_fkey";
ALTER TABLE "public"."member_revision" DROP CONSTRAINT "member_revision_continuity_id_fkey";
ALTER TABLE "public"."member_revision" DROP CONSTRAINT "member_revision_group_id_fkey";
ALTER TABLE "public"."member_revision" DROP CONSTRAINT "member_revision_revision_id_fkey";
ALTER TABLE "public"."package" DROP CONSTRAINT "package_revision_id_fkey";
ALTER TABLE "public"."package_extra" DROP CONSTRAINT "package_extra_package_id_fkey";
ALTER TABLE "public"."package_extra" DROP CONSTRAINT "package_extra_revision_id_fkey";
ALTER TABLE "public"."package_extra_revision" DROP CONSTRAINT "package_extra_revision_continuity_id_fkey";
ALTER TABLE "public"."package_extra_revision" DROP CONSTRAINT "package_extra_revision_package_id_fkey";
ALTER TABLE "public"."package_extra_revision" DROP CONSTRAINT "package_extra_revision_revision_id_fkey";
ALTER TABLE "public"."package_relationship" DROP CONSTRAINT "package_relationship_object_package_id_fkey";
ALTER TABLE "public"."package_relationship" DROP CONSTRAINT "package_relationship_revision_id_fkey";
ALTER TABLE "public"."package_relationship" DROP CONSTRAINT "package_relationship_subject_package_id_fkey";
ALTER TABLE "public"."package_relationship_revision" DROP CONSTRAINT "package_relationship_revision_continuity_id_fkey";
ALTER TABLE "public"."package_relationship_revision" DROP CONSTRAINT "package_relationship_revision_object_package_id_fkey";
ALTER TABLE "public"."package_relationship_revision" DROP CONSTRAINT "package_relationship_revision_revision_id_fkey";
ALTER TABLE "public"."package_relationship_revision" DROP CONSTRAINT "package_relationship_revision_subject_package_id_fkey";
ALTER TABLE "public"."package_revision" DROP CONSTRAINT "package_revision_continuity_id_fkey";
ALTER TABLE "public"."package_revision" DROP CONSTRAINT "package_revision_revision_id_fkey";
ALTER TABLE "public"."package_tag" DROP CONSTRAINT "package_tag_package_id_fkey";
ALTER TABLE "public"."package_tag" DROP CONSTRAINT "package_tag_revision_id_fkey";
ALTER TABLE "public"."package_tag" DROP CONSTRAINT "package_tag_tag_id_fkey";
ALTER TABLE "public"."package_tag_revision" DROP CONSTRAINT "package_tag_revision_continuity_id_fkey";
ALTER TABLE "public"."package_tag_revision" DROP CONSTRAINT "package_tag_revision_package_id_fkey";
ALTER TABLE "public"."package_tag_revision" DROP CONSTRAINT "package_tag_revision_revision_id_fkey";
ALTER TABLE "public"."package_tag_revision" DROP CONSTRAINT "package_tag_revision_tag_id_fkey";
ALTER TABLE "public"."rating" DROP CONSTRAINT "rating_package_id_fkey";
ALTER TABLE "public"."rating" DROP CONSTRAINT "rating_user_id_fkey";
ALTER TABLE "public"."resource" DROP CONSTRAINT "resource_revision_id_fkey";
ALTER TABLE "public"."resource_revision" DROP CONSTRAINT "resource_revision_continuity_id_fkey";
ALTER TABLE "public"."resource_revision" DROP CONSTRAINT "resource_revision_revision_id_fkey";
ALTER TABLE "public"."system_info" DROP CONSTRAINT "system_info_revision_id_fkey";
ALTER TABLE "public"."system_info_revision" DROP CONSTRAINT "system_info_revision_continuity_id_fkey";
ALTER TABLE "public"."system_info_revision" DROP CONSTRAINT "system_info_revision_revision_id_fkey";
ALTER TABLE "public"."tag" DROP CONSTRAINT "tag_vocabulary_id_fkey";
ALTER TABLE "public"."user_following_dataset" DROP CONSTRAINT "user_following_dataset_follower_id_fkey";
ALTER TABLE "public"."user_following_dataset" DROP CONSTRAINT "user_following_dataset_object_id_fkey";
ALTER TABLE "public"."user_following_group" DROP CONSTRAINT "user_following_group_group_id_fkey";
ALTER TABLE "public"."user_following_group" DROP CONSTRAINT "user_following_group_user_id_fkey";
ALTER TABLE "public"."user_following_user" DROP CONSTRAINT "user_following_user_follower_id_fkey";
ALTER TABLE "public"."user_following_user" DROP CONSTRAINT "user_following_user_object_id_fkey";
ALTER TABLE "public"."activity" DROP CONSTRAINT "activity_pkey";
ALTER TABLE "public"."activity_detail" DROP CONSTRAINT "activity_detail_pkey";
ALTER TABLE "public"."group_extra_revision" DROP CONSTRAINT "group_extra_revision_pkey";
ALTER TABLE "public"."group_revision" DROP CONSTRAINT "group_revision_pkey";
ALTER TABLE "public"."harvest_gather_error" DROP CONSTRAINT "harvest_gather_error_pkey";
ALTER TABLE "public"."harvest_job" DROP CONSTRAINT "harvest_job_pkey";
ALTER TABLE "public"."harvest_object" DROP CONSTRAINT "harvest_object_pkey";
ALTER TABLE "public"."harvest_object_error" DROP CONSTRAINT "harvest_object_error_pkey";
ALTER TABLE "public"."harvest_object_extra" DROP CONSTRAINT "harvest_object_extra_pkey";
ALTER TABLE "public"."harvest_source" DROP CONSTRAINT "harvest_source_pkey";
ALTER TABLE "public"."member" DROP CONSTRAINT "member_pkey";
ALTER TABLE "public"."member_revision" DROP CONSTRAINT "member_revision_pkey";
ALTER TABLE "public"."package_extra" DROP CONSTRAINT "package_extra_pkey";
ALTER TABLE "public"."package_extra_revision" DROP CONSTRAINT "package_extra_revision_pkey";
ALTER TABLE "public"."package_relationship_revision" DROP CONSTRAINT "package_relationship_revision_pkey";
ALTER TABLE "public"."package_revision" DROP CONSTRAINT "package_revision_pkey";
ALTER TABLE "public"."package_tag" DROP CONSTRAINT "package_tag_pkey";
ALTER TABLE "public"."package_tag_revision" DROP CONSTRAINT "package_tag_revision_pkey";
ALTER TABLE "public"."resource_revision" DROP CONSTRAINT "resource_revision_pkey";
ALTER TABLE "public"."revision" DROP CONSTRAINT "revision_pkey";
ALTER TABLE "public"."system_info_revision" DROP CONSTRAINT "system_info_revision_pkey";
```

```sql
create index idx_harvest_object_guid on harvest_object(guid);
create index idx_harvest_object_pkg_id on harvest_object(package_id);
create index idx_harvest_object_id on harvest_object_extra(harvest_object_id);
create index idx_harvest_object_err on harvest_object_error(harvest_object_id);
create index idx_package_extend_pkg_id on package_extent(package_id);

create index idx_package_extra_revision_pkg_id on package_extra_revision(package_id);
create index idx_package_extra_revision on package_extra_revision(id);


--special
create index idx_revision_id on revision(id);
--drop index idx_package_resource_pkg_id_resource_id;

create index idx_resource_name on resource(name);


--create index idx_resource_group_pkg_id on resource_group(package_id);
--create index idx_resource_group_revision_pkg_id on resource_group_revision(package_id);
--create index idx_resource_group_revision_rev_id on resource_group_revision(revision_id);
--create index idx_resource_group_revision on resource_group_revision(id);

create index idx_resource_revision on resource_revision(id);
--create index idx_resource_revision_res_grp_id on resource_revision(resource_group_id);
create index idx_member_revision_id on member_revision(id);
create index idx_member_revision_group_id on member_revision(group_id);




drop INDEX idx_package_extra_current;
drop INDEX idx_package_extra_period;
drop INDEX idx_package_extra_period_package;
drop index idx_extra_id_pkg_id;

drop INDEX idx_package_tag_id ;

drop INDEX idx_package_tag_current ;
drop INDEX idx_package_tag_revision_pkg_id_tag_id ;
drop INDEX idx_period_package_tag ;

--drop INDEX idx_resource_group_period ;
--drop INDEX idx_resource_group_period_package ;
--drop INDEX idx_resource_group_current ;

drop INDEX idx_resource_period;
drop INDEX idx_resource_current;
--drop INDEX idx_resource_period_resource_group;

drop index idx_package_group_period_package_group;
drop index "idx_package_group_current";


drop index idx_pkg_id;
drop index idx_pkg_name;
drop index idx_pkg_rev_id;
drop index idx_pkg_sid;
drop index idx_pkg_slname;
drop index idx_pkg_sname;
drop index idx_pkg_srev_id;
drop index idx_pkg_stitle;
drop index idx_pkg_suname;
drop index idx_pkg_title;
drop index idx_pkg_uname;
```

### DELETE deleted packages

```sql
begin; 
    update package set state = 'to_delete' where state <> 'active' and revision_id in (select id from revision where timestamp < now() - interval '1 day');
    update package set state = 'to_delete' where owner_org is null;
    delete from resource_revision where package_id in (select id from package where state = 'to_delete' );
    delete from package_tag_revision where package_id in (select id from package where state = 'to_delete');
    delete from member_revision where table_id in (select id from package where state = 'to_delete');
    delete from package_extra_revision where package_id in (select id from package where state = 'to_delete');
    delete from package_revision where id in (select id from package where state = 'to_delete');
    delete from package_tag where package_id in (select id from package where state = 'to_delete');
    delete from resource_view where resource_id in (select id from resource where package_id in (select id from package where state = 'to_delete'));
    delete from resource where package_id in (select id from package where state = 'to_delete');
    delete from package_extra where package_id in (select id from package where state = 'to_delete');
    delete from member where table_id in (select id from package where state = 'to_delete');
    delete from harvest_object_error hoe using harvest_object ho where ho.id = hoe.harvest_object_id and package_id  in (select id from package where state = 'to_delete');
    delete from harvest_object_extra hoe using harvest_object ho where ho.id = hoe.harvest_object_id and package_id  in (select id from package where state = 'to_delete');
    delete from harvest_object where package_id in (select id from package where state = 'to_delete');
    delete from package where id in (select id from package where state = 'to_delete'); 
commit;
```

# Database Schema

![Schema](images/relationships.real.compact.png)
