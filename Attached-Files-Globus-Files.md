## Finding the path on disk to an attached file for work:

```
w=Work.find(6598)
wv=w.head
attached_file = wv.attached_files[0] # the first attached file for this work version
ActiveStorage::Blob.service.path_for(attached_file.file.key)
 => "/data/h2-files/65/98/6598/1/starter_dataset.zip"
```

## Finding a file in Globus for a work:

Start in H2 (sul-h2-prod) to collect some metadata about the work (sunet of depositor and version):
```
w=Work.find(6598)
w.depositor.sunetid
 => "elysiaqs"
w.head.version
 => 1
```

Go to sdr-api (sdr-api-prod), which has the mount, and then search by sunet, workid and version:

```
ls -al /globus/sdr_ingest/prod/uploads/elysiaqs/work6598/version1
```

Note that for Globus uploaded files, the file itself will *not* be on disk in the usual /data/h2-files mount.  Instead, the cocina structure that is passed to sdr-api will indicate this is a globus file, and sdr-api will actually fetch from globus.

## Destroying attached file (including on disk)

Careful, this deletes files on disk as well as the attached model objects.
```
w=Work.find(6598)
wv=w.head
wv.attached_files.destroy_all
```

## Kicking off a fetch globus job again

If for some reason you want to rerun the `FetchGlobusJob` again, and the work_version is in the `first_draft` or `version_draft` state, you can just send initiate this event:


```
w=Work.find(6598)
wv=w.head
wv.fetch_globus!
```

This will put the work_version into the `fetch_globus_first_draft` or `fetch_globus_version_draft` state, which will then cause the `WorkObserver` to start the job.