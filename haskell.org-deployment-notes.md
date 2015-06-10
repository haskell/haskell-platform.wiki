This page is a place for notes on how to deploy/modify the Haskell Platform section of haskell.org.

- There are two servers used for haskell.org:
  - `webhost.haskell.org`
    - access is only by sftp
    - log in as user `platform-site`
    - platform files reside in the `platform` sub-directory
  - `downloads.haskell.org`
    - operated by the fastly CDN
    - only accessible by IP address, currently 23.253.148.101

- For access, contact:
  1. admin@haskell.org
  2. the [haskell-infrastructure](http://community.galois.com/mailman/listinfo/haskell-infrastructure) mailing list 
  3. Gershom Bazerman <gershomb@gmail.com>
