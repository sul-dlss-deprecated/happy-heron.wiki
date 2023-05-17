Finding the path on disk to an attached file for work:

```
w=Work.find(6598)
wv=w.head
attached_file = wv.attached_files[0] # the first attached file for this work version
ActiveStorage::Blob.service.send(:path_for,attached_file.file.key)
 => "/data/h2-files/65/98/6598/1/starter_dataset.zip"
```