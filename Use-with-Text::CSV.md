 use Text::CSV;
 use Data::StaticTable;
 my $t1 := Data::StaticTable.new(csv(in => "myfile.csv")):data-has-header;

