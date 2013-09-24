=head1 Engineering Goals for Database Design

=over

=item 1

Portable Dataformat

=item 2

Store I<raw> data I<with> timestamps and choice of datatype (byte,int32,int64,float64)

=item 3

Store consolidated data in float64 type like rrdtool-1.x using configurable consolidation functions.

=item 4

Hidden datastores for complex consolidation function like holt winters aberrant behaviour detection

=item 5

plugin interface for consolidation functions

=back

=head2 Reference

L<Issue 15|https://github.com/oetiker/rrdtool-2.x/issues/15>