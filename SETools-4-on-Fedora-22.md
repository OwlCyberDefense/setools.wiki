To use SETools4 locally on Fedora 22, you'll need to install the following packages:
* bison
* flex
* gcc
* libsepol-devel
* libsepol-static
* libselinux-devel
* python-networkx
* python-mock
* swig
* bzip2-devel
* python-qt5 (if using GUI tools)

Fedora 22 does not have libsepol 2.4; apply a patch to allow SETools to work with libsepol 2.3:

    $ patch -p1 < patches/use-libsepol-2.3.diff

At this point you should be able to run the unit tests, which will also compile the C portion of SETools:

    $ python setup.py test

You'll get these errors due to bugs in libsepol-2.3:

    ======================================================================
    FAIL: test_009_lookup_cat_not_assoc (tests.policyrep.mls.LevelTest)
    Level lookup with category not associated with sensitivity.
    ----------------------------------------------------------------------
    Traceback (most recent call last):
      File "/root/setools/tests/policyrep/mls.py", line 489, in test_009_lookup_cat_not_assoc
        self.assertRaises(InvalidLevel, level_factory, self.p.policy, "s0:c0,c4")
    AssertionError: InvalidLevel not raised
    
    ======================================================================
    FAIL: test_007_range_lookup_invalid_range_low (tests.policyrep.mls.RangeTest)
    Range lookup with an invalid range (low).
    ----------------------------------------------------------------------
    Traceback (most recent call last):
      File "/root/setools/tests/policyrep/mls.py", line 730, in test_007_range_lookup_invalid_range_low
        self.assertRaises(InvalidRange, range_factory, self.p.policy, "s0:c13-s2:c13")
    AssertionError: InvalidRange not raised
    
    ======================================================================
    FAIL: test_008_range_lookup_invalid_range_high (tests.policyrep.mls.RangeTest)
    Range lookup with an invalid range (high).
    ----------------------------------------------------------------------
    Traceback (most recent call last):
      File "/root/setools/tests/policyrep/mls.py", line 735, in test_008_range_lookup_invalid_range_high
        self.assertRaises(InvalidRange, range_factory, self.p.policy, "s0-s0:c13")
    AssertionError: InvalidRange not raised
    
    ----------------------------------------------------------------------
These errors would only be hit if an invalid level or range is entered by the user and only if a category was not associated to a level; libsepol may not correctly detect they are invalid.  Reference Policy associates all categories to all levels (Fedora's policy is based on Reference Policy), so these errors should never be hit except on custom policies.

You should be able to use the command line tools locally now.  If you installed python-qt5, the GUI tools should also be usable.

    $ ./seinfo
    Statistics for policy file: /etc/selinux/targeted/policy/policy.29
    Policy Version: 29 (MLS enabled)
      Classes:            83    Permissions:       434
      Sensitivities:       1    Categories:       1024
      Types:            4638    Attributes:        357
      Users:               8    Roles:              14
      Booleans:          293    Cond. Expr.:       344
      Allow:          102645    Neverallow:          0
      Auditallow:        154    Dontaudit:        8448
      Type_trans:      66170    Type_change:        74
      Type_member:        35    Range_trans:      5466
      Role allow:         30    Role_trans:        414
      Constraints:        32    Validatetrans:       0
      MLS Constrain:      71    MLS Val. Tran:       0
      Initial SIDs:       27    Fs_use:             28
      Genfscon:          101    Portcon:           576
      Netifcon:            0    Nodecon:             0
      Permissives:        14    Polcap:              2
