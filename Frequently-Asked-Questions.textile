<ul class="toc">
	<li>
		Evaluating Bricolage
		<ul>
			<li>
				<a href="#s1q1">Does Bricolage support databases other than PostgreSQL?</a>
			</li>
			<li>
				<a href="#s1q2">Are there any pre-compiled packages for Bricolage?</a>
			</li>
			<li>
				<a href="#s1q3">Are there any Bricolage System that runs directly from CD?</a>
			</li>
			<li>
				<a href="#s1q4">How well does Bricolage perform?</a>
			</li>
			<li>
				<a href="#s1q5">What are the advantages to using Bricolage?</a>
			</li>
			<li>
				<a href="#s1q6">How does Bricolage compare to other content management systems?</a>
			</li>
			<li>
				<a href="#s1q7">Who uses Bricolage?</a>
			</li>
			<li>
				<a href="#s1q8">Are there any commercial support offerings for Bricolage?</a>
			</li>
			<li>
				<a href="#s1q9">Does Bricolage run on Apache 2?</a>
			</li>
			<li>
				<a href="#s1q10">Does Bricolage run on Windows?</a>
			</li>
		</ul>
	</li>
	<li>
		Element Administration
		<ul>
			<li>
				<a href="#s2q1">I added a field to an element and deleted it, and now I can&#x2019;t add a new field with the same name. Why not?</a>
			</li>
			<li>
				<a href="#s2q2">I created a new subelement element type but it does not appear in the list of elements for which I can choose to create a template. Where is it?</a>
			</li>
		</ul>
	</li>
	<li>
		Templating
		<ul>
			<li>
				<a href="#s3q1">I added a template to a category and then deleted it, and now I can&#x2019;t add a new template with the same name. Why not?</a>
			</li>
			<li>
				<a href="#s3q2">I get an compile error when I try to use <code>$story</code> or <code>$element</code> in a Mason template <code>&lt;%once&gt;</code> block. What gives?</a>
			</li>
			<li>
				<a href="#s3q3">My templates are outputting binary data or converting output to a character set other than UTF-8, but the output is getting messed up. What gives?</a>
			</li>
		</ul>
	</li>
	<li>
		Errors
		<ul>
			<li>
				<a href="#s4q1">If <code>make cpan</code> fails, what can I do?</a>
			</li>
			<li>
				<a href="#s4q2">Why does <code>make install</code> exit with the error <q>Missing or empty inst/bricolage.sql!</q>?</a>
			</li>
			<li>
				<a href="#s4q3">Why does <code>make install</code> exit with the error <q>Unable to set bricolage.conf variable APACHE_BIN to &quot;/usr/local/apache/bin/httpd&quot;</q>?</a>
			</li>
			<li>
				<a href="#s4q4">Why does <code>make install</code> exit with the error <q>IDENT authentication failed for user &quot;postgres&quot;</q>?</a>
			</li>
			<li>
				<a href="#s4q5">Why do I get a 404 when I connect to the Bricolage UI and get an error like the following in Apache&#x2019;s <em>error_log</em>?</a>
			</li>
			<li>
				<a href="#s4q6">When I try to login to Bricolage, I get redirected to <em>/login</em>, but the page is blank. There&#x2019;s nothing in the HTML source except <code>&lt;html&gt;&lt;head&gt;&lt;/head&gt;&lt;/html&gt;</code> or nothing at all. There are no errors in the error log or the access log. What&#x2019;s wrong?</a>
			</li>
			<li>
				<a href="#s4q7">When I try to login to Bricolage, I get redirected to <em>/login</em>, but the web server reported a <q>500 Internal Server Error</q>. What&#x2019;s wrong?</a>
			</li>
			<li>
				<a href="#s4q8">I&#x2019;m trying to restore a backup of the Bricolage database, but I keep getting an error like this: <q>ERROR: Function login_avail(varchar, numeric, numeric) does not exist</q>. What gives?</a>
			</li>
			<li>
				<a href="#s4q9">Why do I get the error <q>Can&#x2019;t locate object method &quot;&quot; via package &quot;HTML::Mason::Lexer&quot;</q>?</a>
			</li>
			<li>
				<a href="#s4q10">I keep clicking the <q>Click here to start</q> link on the very first Bricolage page I see, but it keeps just opening up a new window with <q>Click here to start</q> again. What gives?</a>
			</li>
			<li>
				<a href="#s4q11">Bricolage seems to be automatically changing my accented and other non-ASCII characters: when I enter element content with accented characters <q>à</q>s become <q>Ã¨</q>s and similar things occur to other accented characters. What&#x2019;s going on?</a>
			</li>
			<li>
				<a href="#s4q12">Why do accented and other non-ASCII characters look right in Bricolage&#x2019;s internal preview, but not on my own preview server or my production server?</a>
			</li>
			<li>
				<a href="#s4q13">The Bricolage SOAP server segfaults when I try to use it. What gives?</a>
			</li>
		</ul>
	</li>
	<li>
		Miscellaneous
		<ul>
			<li>
				<a href="#s5q1">What does <q>Bricolage</q> mean?</a>
			</li>
			<li>
				<a href="#s5q2">Where can I get more information?</a>
			</li>
			<li>
				<a href="#s5q3">I can&#x2019;t get my head around the idea of workflow. Is there any documentation on it?</a>
			</li>
			<li>
				<a href="#s5q4">Why do searches return only objects with fields that start with my query string, rather than containing the query string anywhere in the field?</a>
			</li>
			<li>
				<a href="#s5q5">Why can&#x2019;t I see all the stories I should see in Find Stories/Find Media/Find Templates ?</a>
			</li>
			<li>
				<a href="#s5q6">Does Bricolage have a memory leak?</a>
			</li>
			<li>
				<a href="#s5q7">I accidentally deleted a category and now I can&#x2019;t create it again. How do I get my category back?</a>
			</li>
			<li>
				<a href="#s5q8">What is the difference between URIs and and Fixed URIs? What is the relevance/standard use/importance of this feature in Bricolage 1.10?</a>
			</li>
		</ul>
	</li>
</ul>
<h2>Evaluating Bricolage</h2> 
<dl>
	<dt>
		<a id="s1q1">Does Bricolage support databases other than PostgreSQL?</a>
	</dt>
	<dd>
		<p>
			PostgreSQL supported and maintained for versions up to and including 1.10.5. Both PostreSQL and MySQL are supported in the <a href="http://preview.bricolage.cc/news/announce/2008/04/30/bricolage-1.11.0/" title="Read more about the Bricolage-Devel 1.11.0 release">Bricolage-Devel 1.11.0 release</a> and will be included the in next production release of Bricolage, which is slated for summer 2008. 
		</p>
	</dd>
	<dt>
		<a id="s1q2">Are there any pre-compiled packages for Bricolage?</a>
	</dt>
	<dd>
		<p>
			There is a FreeBSD port for most versions of Bricolage. To use it, simply update your ports tree, and then:
		</p>
<pre>cd /usr/ports/www/bricolage
make
make install</pre> 
		<p>
			There is also an experimental Debian package for Bricolage. To install it, add these lines to your <em>/etc/apt/sources.list</em> file:
		</p>
<pre># bricolage
deb http://tetsuo.geekhive.net/mark/debian/unstable /
deb&#x002d;src http://tetsuo.geekhive.net/mark/debian/unstable /</pre> 
		<p>
			Then do this (as root):
		</p>
<pre>apt&#x002d;get install bricolage&#x002d;db
apt&#x002d;get install bricolage</pre> 
		<p>
			Then just point your Web browser to your local box on port 8080. This should work so long as you don&#x2019;t have anything else running on port 8080.
		</p>
	</dd>
	<dt>
		<a id="s1q3">Are there any Bricolage System that runs directly from CD?</a>
	</dt>
	<dd>
		<p>
			You can run Bricolage directly from CD using the <a href="http://www.bricolage.cc/downloads/" title="Download the latest Bricolage VMware image">latest Bricolage VMware image</a>, which is available on the <a href="http://www.bricolage.cc/downloads/" title="Download Bricolage &#x2014; the enterprise-class CMS &#x2014; today">Bricolage downloads page</a>.
		</p>
		<p>
			There is also a defunct project to make a KNOPPIX-style CD for Bricolage. Informally this CD is known as <q>KNOPPIX with Bricolage.</q> It is a CD that contains a Linux Distribution (Debian in this case) with Bricolage 1.6 preinstalled. The system is self-contained on a CD and the user merely needs to boot an i386-compatible computer from the CD. The CD will not in any way alter the content of your hard disk. This CD used to be useful for evaluating Bricolage since it removes the hassle of installation, but given that Bricolage 1.6 is years out of date, it&#x2019;s no longer really useful.
		</p>
	</dd>
	<dt>
		<a id="s1q4">How well does Bricolage perform?</a>
	</dt>
	<dd>
		<p>
			As far as we know, no one has performed any benchmarks comparing Bricolage to other content management systems. But the performance of Bricolage is irrelevant to a public facing site. As a back office content management and publishing system, Bricolage does not host web sites or serve content. Rather, when documents are published in Bricolage, they are pushed through templates and the resulting files are distributed to your Web server. So if your Bricolage templates output static HTML, your public Web server should serve your content very fast indeed since performanc depends entirely on the scalability of your Web server.
		</p>
		<p>
			All that said, the <a href="http://www.sportsnet.ca">Sportsnet Bricolage installation</a> had 70,000 stories in it as of June 1, 2008.
		</p>
	</dd>
	<dt>
		<a id="s1q5">What are the advantages to using Bricolage?</a>
	</dt>
	<dd>
		<p>
			There are a number of advantages to using Bricolage, including separation of content from presentation, multi-site management, and highly flexible Perl- and PHP-based templating. See the <q><a href="/about/benefits/" title="Bricolage Benefits">Benefits</a></q> section of the site for more in-depth information.
		</p>
		<p class="more">
			<a href="/about/benefits/" title="Benefits of Bricolage">Read more</a>
		</p>
	</dd>
	<dt>
		<a id="s1q6">How does Bricolage compare to other content management systems?</a>
	</dt>
	<dd>
		<p>
			It has received praise for being as good as or better than commercial alternatives. See this <a href="http://www.eweek.com/article2/0,1895,1627957,00.asp" title="Web Content Management Face-Off"><cite>eWeek</cite> <q>Web Content Management Faceoff</q></a> for an example.
		</p>
	</dd>
	<dt>
		<a id="s1q7">Who uses Bricolage?</a>
	</dt>
	<dd>
		<p>
			So many organizations that there is a whole section of the site, <a href="/about/sites/" title="Bricolage Sites">Bricolage sites</a>, dedicated to successful Bricolage implementations.
		</p>
		<p class="more">
			<a href="/about/sites/" title="Bricolage Sites">Read more</a>
		</p>
	</dd>
	<dt>
		<a id="s1q8">Are there any commercial support offerings for Bricolage?</a>
	</dt>
	<dd>
		<p>
			Yes, everything from professional consulting services, training, technical support, and hosting. See the <a href="/support/commercial/" title="Commercial Support">Commercial Support</a> page for details.
		</p>
		<p class="more">
			<a href="/support/commercial/" title="Commercial Support">Read more</a>
		</p>
	</dd>
	<dt>
		<a id="s1q9">Does Bricolage run on Apache 2?</a>
	</dt>
	<dd>
		<p>
			Apache 2 support is included in the <a href="http://preview.bricolage.cc/news/announce/2008/04/30/bricolage-1.11.0/" title="Read more about the Bricolage-Devel 1.11.0 release">Bricolage-Devel 1.11.0 release</a> and will be included in the next production release of Bricolage, which is scheduled for summer 2008.
		</p>
	</dd>
	<dt>
		<a id="s1q10">Does Bricolage run on Windows?</a>
	</dt>
	<dd>
		<p>
			You can run Bricolage on Windows using the <a href="http://www.bricolage.cc/downloads/" title="Download the latest Bricolage VMware image">latest Bricolage VMware image</a>, which is available on the <a href="http://www.bricolage.cc/downloads/" title="Download Bricolage &#x2014; the enterprise-class CMS &#x2014; today">Bricolage downloads page</a>.
		</p>
	</dd>
</dl>
<h2>Element Administration</h2> 
<dl>
	<dt>
		<a id="s2q1">I added a field to an element and deleted it, and now I can&#x2019;t add a new field with the same name. Why not?</a>
	</dt>
	<dd>
		<p>
			Fields cannot have the same name, even if they&#x2019;ve been deleted. This is because you might have older stories around that use the old name, and still republish them to templates that use the old name.
		</p>
		<p>
			The solution is to give the new version of the field a different name, but make the <q>Label</q> the same. So you might have a name like <q>new_paragraph</q> and the label <q>Paragraph</q>. Just remember to change any references to the old field name in your templates to use the new field name.
		</p>
	</dd>
	<dt>
		<a id="s2q2">I created a new subelement element type but it does not appear in the list of elements for which I can choose to create a template. Where is it?</a>
	</dt>
	<dd>
		<p>
			Did you add it as a subelement to a document element type, or as a subelement to any element type that&#x2019;s part of a document element type hierarchy? If not, it won&#x2019;t show up in the template select list. This behavior has to do with sites; only story and media element types are associated with sites, so to create a new template in a workflow (which is associated with a site), it looks for all the story and media element types associated with that site, and then adds all subelement types of those element types. So unless your new subelement type is associated with a story or media element, you won&#x2019;t see it when you go to create a new template.
		</p>
	</dd>
</dl>
<h2>Templating</h2> 
<dl>
	<dt>
		<a id="s3q1">I added a template to a category and then deleted it, and now I can&#x2019;t add a new template with the same name. Why not?</a>
	</dt>
	<dd>
		<p>
			Deleted template profiles don&#x2019;t actually get deleted but instead marked inactive in the database. This prevents creating a new template with the same name in them same category in the same output channel. Bricolage 1.10 and above offer to reactivate a deactivated template when you try to create it, but earlier users of Bricolage were out of luck.
		</p>
		<p>
			If you&#x2019;re not running Bricolage 1.10 or later, a deleted (that is, deactivated) template can be brought back by updating the database directly and querying against the output channel ID and the template&#x2019;s file name:
		</p>
<pre>psql &#x002d;U [username] &#x002d;d [databasename] &#x002d;c \
  &quot;UPDATE formatting SET active = 1 \
   WHERE  output_channel__id = [ocid] \
              AND file_name = &#39;[path]&#39;&quot;</pre> 
		<p>
			The arguments in brackets above are:
		</p>
		<div class="list">
			<ul>
				<li>
					<p>
						<strong>username</strong>: The username for your Bricolage PostgreSQL user. This is the username that Bricolage itself uses to connect to the PostgreSQL database, and which is listed as the <code>DBI_USER</code> <em>bricolage.conf</em> directive.
					</p>
				</li>
				<li>
					<p>
						<strong>databasename</strong>: The name of the Bricolage database. This is the database that Bricolage itself users, and which is listed as the <code>DB_NAME</code> <em>bricolage.conf</em> directive.
					</p>
				</li>
				<li>
					<p>
						<strong>ocid</strong>: The ID of the output channel that the template is in.
					</p>
				</li>
				<li>
					<p>
						<strong>path</strong>: The full URI path name of the template. This is a combination of the category path and the name of the template, usually constructed from the element type for which it is created. For example, a Mason template created for the element type with the key name <q>book_review</q> in the category <em>/reviews/books</em> would be called <em>/reviews/books/book_review.mc</em>.
					</p>
				</li>
			</ul>
		</div>
	</dd>
	<dt>
		<a id="s3q2">I get an compile error when I try to use <code>$story</code> or <code>$element</code> in a Mason template <code>&lt;%once&gt;</code> block. What gives?</a>
	</dt>
	<dd>
		<p>
			To check the syntax of a Mason template as you develop it, Bricolage creates a Mason interpreter and compiles the template. Because <code>&lt;%once&gt;</code> blocks are designed to execute only once, Mason actually executes them during the compile. Of course, there is no <code>$story</code> or <code>$element</code> object when you&#x2019;re editing a template, only when you&#x2019;re publishing or previewing a story.
		</p>
		<p>
			But since these objects are available in a <code>&lt;%once&gt;</code> block during a publish or preview, and as of Bricolage 1.6.14 and 1.8.0 the <code>$burner</code> object is <em>always</em> available, you can use the <code>$story</code> or <code>$element</code> object in a <code>&lt;%once&gt;</code> block like this:
		</p>
<pre>&lt;%once&gt;;
unless ($burner&#x002d;&gt;get_mode == SYNTAX_MODE) {
    # Do stuff with $story or $element.
}
&lt;/%once&gt;</pre> 
	</dd>
	<dt>
		<a id="s3q3">My templates are outputting binary data or converting output to a character set other than UTF-8, but the output is getting messed up. What gives?</a>
	</dt>
	<dd>
		<p>
			You need to set the proper encoding for your output. All content in Bricoalge is UTF-8, and so that&#x2019;s the default value that the burner uses to output files. If your templates are outputting something other than UTF-8, however, you need to tell the burner what you&#x2019;re outputting. Use the <code>set_encoding()</code>method to do so:
		</p>
<pre>$burner&#x002d;&gt;set_encoding(&#39;iso&#x002d;8859&#x002d;1&#39;);</pre> 
		<p>
			If you&#x2019;re outputting binary data, set the output to <q>raw</q>:
		</p>
<pre>$burner&#x002d;&gt;set_encoding(&#39;raw&#39;);</pre> 
	</dd>
</dl>
<h2>Errors</h2> 
<dl>
	<dt>
		<a id="s4q1">If <code>make cpan</code> fails, what can I do?</a>
	</dt>
	<dd>
		<p>
			Bricolage depends heavily on CPAN modules. The purpose of <code>make cpan</code> is to verify that the required CPAN modules exist and, if not, fetch and install them from CPAN, whenever possible. In the worst case where it cannot handle the an error automatically, it gives instruction on how to do it manually. Usually, the instruction tell you to:
		</p>
<pre>perl &#x002d;MCPAN &#x002d;e shell
look package::module
perl Makefile.PL
make
make test
make install</pre> 
		<p>
			where <code>package::module</code> is the name of the file to look for.
		</p>
		<p>
			Sometimes, it will exit with a error without telling you what to do. Read the last few lines of the output. See which <code>package::module</code> caused the error. Then manually install the module using the procedure outlined above. If, when carrying out the procedures described above, <code>make test</code> fails, you might still want to go ahead with <code>make install</code> nonetheless. However, bear in mind that the module might not always function properly. After this, rerun <code>make cpan</code>.
		</p>
		<p>
			Sometimes, <code>make cpan</code> reports that a CPAN module is not found. This could be because it is trying to get an older version of the CPAN module which CPAN no longer hosts because your CPAN index file is out-of-date and needs to be refreshed. To refresh your CPAN index file,
		</p>
<pre>perl &#x002d;MCPAN &#x002d;e &quot;reload index&quot;</pre> 
		<p>
			and repeat <code>make cpan</code>.
		</p>
		<p>
			Sometimes you might need to update your CPAN bundle, itself:
		</p>
<pre>perl &#x002d;MCPAN &#x002d;e &quot;install Bundle::CPAN&quot;</pre> 
	</dd>
	<dt>
		<a id="s4q2">Why does <code>make install</code> exit with the error <q>Missing or empty inst/bricolage.sql!</q>?</a>
	</dt>
	<dd>
		<p>
			You checked Bricolage out from Subversion and didn&#x2019;t run <code>make dist</code>. Do something like this:
		</p>
<pre># make dist
[lots of output...]
# cd bricolage&#x002d;1.10.2
# make install</pre> 
	</dd>
	<dt>
		<a id="s4q3">Why does <code>make install</code> exit with the error <q>Unable to set bricolage.conf variable APACHE_BIN to &quot;/usr/local/apache/bin/httpd&quot;</q>?</a>
	</dt>
	<dd>
		<p>
			Most likely it&#x2019;s because you&#x2019;re installing Bricolage on Red Hat 8 or later and haven&#x2019;t gotten around to reading <em>README.RedHat</em>. In fact, a fair number of Perl modules will fail to install or test properly with Perl 5.8 on Red Hat 8. This is because Red Hat is configured such that it defaults to a Unicode character set. Bricolage prefers this, of course, since all Bricolage data is stored in the database is Unicode. However, it does require that you set the <code>LANG</code> environment variable on Red Hat 8, like this:
		</p>
<pre>export LANG=en_US</pre> 
		<p>
			From what we&#x2019;ve heard, <code>LANG</code> must not include <q>utf8</q>. Presumably you should set <code>LANG</code> to a value for your local language. At any rate, you&#x2019;ll need to make sure that this is set in your shell in order to install Bricolage and all of its modules, and you may need to include it in your <em>httpd.conf</em> file, as well:
		</p>
<pre>PerlSetEnv LANG en_US</pre> 
		<p>
			We&#x2019;ve also heard that you can set the <code>LANG</code> environment variable globally in the <em>/etc/sysconfig/i18n</em> file. Then you wouldn&#x2019;t need to worry about it anywhere else.
		</p>
	</dd>
	<dt>
		<a id="s4q4">Why does <code>make install</code> exit with the error <q>IDENT authentication failed for user &quot;postgres&quot;</q>?</a>
	</dt>
	<dd>
		<p>
			I&#x2019;m not sure why the IDENT fails. In <em>inst/db_grant.pl</em>, we switch EUID to that of <q>postgres</q>. Maybe more things need to be set in order to convince PostgreSQL that you&#x2019;re logging in as <q>postgres</q> instead of <q>root</q>?
		</p>
		<p>
			You can work around the problem by ignoring it; in <em>pg_hba.conf</em>:
		</p>
<pre>#local  all     all                                ident sameuser
#host   all     all     127.0.0.1    255.0.0.0     ident sameuser
local   all     all                                trust
host    all     all     127.0.0.1    255.0.0.0     trust
host    all     all     0.0.0.0      0.0.0.0       reject</pre> 
		<p>
			A short introduction to <em>pg_hba.conf</em> can be found in <a href="http://www.bricolage.cc/docs/api/current/Bric/DBA.html">Bric::DBA</a>, and it is more thoroughly documented in the <a href="http://www.postgresql.org/docs/current/interactive/client-authentication.html">PostgreSQL manual</a>.
		</p>
	</dd>
	<dt>
		<a id="s4q5">Why do I get a 404 when I connect to the Bricolage UI and get an error like the following in Apache&#x2019;s <em>error_log</em>?</a>
	</dt>
	<dd>
<pre>[error] [client 127.0.0.1] Error executing AccessHandler: \
Bric::App::Session &#x002d;&#x002d; \
/usr/local/lib/perl5/site_perl/5.8.0/Bric/App/Session.pm &#x002d;&#x002d; 236
Difficulties tie&#39;ing the session hash to file &#39;/tmp/bricolage/session&#39;</pre> 
		<p>
			Most likely it is because one or more files or directories in your Bricolage temp directory are no longer writable by the Apache user. You need to <code>chown</code> the temp file directories and restart Bricolage (if <q>nobody</q> is your Apache user):
		</p>
<pre>sudo chown &#x002d;R nobody:nobody $BRICOLAGE_ROOT/tmp
sudo bric_apachectl restart</pre> 
	</dd>
	<dt>
		<a id="s4q6">When I try to login to Bricolage, I get redirected to <em>/login</em>, but the page is blank. There&#x2019;s nothing in the HTML source except <code>&lt;html&gt;&lt;head&gt;&lt;/head&gt;&lt;/html&gt;</code> or nothing at all. There are no errors in the error log or the access log. What&#x2019;s wrong?</a>
	</dt>
	<dd>
		<p>
			We&#x2019;ve seen this a couple of times, but the cause was different each time. On one occasion, there was a <code>FilesMatch</code> directive in a separate <code>VirtualHost</code> directive in <em>httpd.conf</em> that was preventing Mason from seeing any of the Bricolage UI components. The directive that caused the problem looked like this:
		</p>
<pre>&lt;FilesMatch &quot;\.mas&quot;&gt;
  SetHandler  perl&#x002d;script
  PerlHandler Bric::App::Handler
&lt;/FilesMatch&gt;</pre> 
		<p>
			I have no idea why this would have caused a problem, but when it was removed, Bricolage started working again.
		</p>
		<p>
			On another occasion, a user noticed that the files <em>comp/login/dhandler</em> and <em>comp/login/welcome.html</em> were empty. This caused the equivalent of a <q>Document Contains No Data</q> error, only it didn&#x2019;t. When a document contains no data, a Mozilla setting can sometimes force the <code>&lt;html&gt;&lt;head&gt;&lt;/head&gt;&lt;/html&gt;</code> to be added. The problem was fixed by reinstalling Bricolage (a <code>make upgrade</code> would probably do the trick, too), but it&#x2019;s likely that simply copying these two files from the Bricolage source directories to your installed component root will correct the problem. Holler on the bricolage users <a href="/support/lists/" title="Subscribe to the Bricoalge mail lists">mailing list</a> if it doesn&#x2019;t.
		</p>
	</dd>
	<dt>
		<a id="s4q7">When I try to login to Bricolage, I get redirected to <em>/login</em>, but the web server reported a <q>500 Internal Server Error</q>. What&#x2019;s wrong?</a>
	</dt>
	<dd>
		<p>
			Look in your Apache <em>error_log</em> file. If you find an error along the lines of
		</p>
<pre>cannot login ...</pre> 
		<p>
			Then you need to update your <em>pg_hba.conf</em> file as described in the section <q>Why does <code>make install</code> exit with the following error?</q> If you issue the following command on the command line:
		</p>
<pre>/usr/local/pgsql/bin/pgsql &#x002d;U bric bric</pre> 
		<p>
			you will get
		</p>
<pre>IDENT authentication failed for user &amp;quot;bric&amp;quot;</pre> 
		<p>
			Thus demonstrating that you&#x2019;re dealing with a PostgreSQL configuration issue, rather than a Bricolage issue.
		</p>
	</dd>
	<dt>
		<a id="s4q8">I&#x2019;m trying to restore a backup of the Bricolage database, but I keep getting an error like this: <q>ERROR: Function login_avail(varchar, numeric, numeric) does not exist</q>. What gives?</a>
	</dt>
	<dd>
		<p>
			This is a known issue with PostgreSQL&#x2019;s pg_dump utility—it&#x2019;s not smart enough to handle circular dependencies. The PostgreSQL developers <a href="http://archives.postgresql.org/pgsql-bugs/2002-09/msg00278.php">are aware of the issue</a>. New features of PostgreSQL 7.3 and later allowed Bricolage to circumvent the entire problem. We recommend an upgrade to the latest stable release.
		</p>
		<p>
			But if that&#x2019;s not an option, the workaround is to edit your SQL dump file so that the Bricolage database will load properly. In your SQL dump file, search for and remove the line containing the string <code>CONSTRAINT &quot;ck_usr__login&quot;</code>. This should remove the creation of the constraint that uses the <code>login_avail()</code> function before the function is created. Next, go to the very end of the SQL dump file and add these lines:
		</p>
<pre>ALTER TABLE usr ADD CONSTRAINT ck_usr__login
CHECK (login_avail(LOWER(login), active, id));</pre> 
		<p>
			This will add the constraint at the very end of the load, when both the <code>usr</code> table and the <code>login_avail()</code> function have been created. Now you should be able to load the database and get back to work!
		</p>
	</dd>
	<dt>
		<a id="s4q9">Why do I get the error <q>Can&#x2019;t locate object method &quot;&quot; via package &quot;HTML::Mason::Lexer&quot;</q>?</a>
	</dt>
	<dd>
		<p>
			This is a bug in Perl. It is caused by the presence of Unicode in a Mason template, and dates from a period when Perl&#x2019;s regular expressions had some difficulty with Unicode. It was fixed in Perl 5.8.1. Upgrade to the latest version of Perl and you should be good to go.
		</p>
	</dd>
	<dt>
		<a id="s4q10">I keep clicking the <q>Click here to start</q> link on the very first Bricolage page I see, but it keeps just opening up a new window with <q>Click here to start</q> again. What gives?</a>
	</dt>
	<dd>
		<p>
			I&#x2019;m going to go out on a limb here and guess that you&#x2019;re using Safari 1.1.1 or earlier on Mac OS X. Prior to the release of version 1.2, Safari had a JavaScript bug wherein it didn&#x2019;t know the name of a window. The <q>Click here to start</q> link opens a new named window, but since Safari doesn&#x2019;t know that it&#x2019;s named, Bricolage&#x2019;s JavaScript can&#x2019;t tell that it&#x2019;s named, either, and so keeps trying to get you to open a window with the correct name. It&#x2019;ll never happen. We recommend that you upgrade to the latest version of Safari.
		</p>
		<p>
			But if a Safari upgrade is out of the question, there are two ways to resolve this issue: First, don&#x2019;t use Safari. This is the preferred solution, and since there are some other great Browsers for Mac OS X (notably Camino, Firefox, and Mozilla), it&#x2019;s a real option for most Bricolage users. The second solution is to disable the named window by adding the undocumented configuration directive <code>NO_TOOLBAR</code> to your <em>bricolage.conf</em> file with a false value. The downside of this approach, however, is that all users of Bricolage will now be using Bricolage in a window with the back button, and this can potentially lead to problems with the state of story objects while you&#x2019;re editing them. However, if you never use the back button, it should be fine.
		</p>
	</dd>
	<dt>
		<a id="s4q11">Bricolage seems to be automatically changing my accented and other non-ASCII characters: when I enter element content with accented characters <q>à</q>s become <q>Ã¨</q>s and similar things occur to other accented characters. What&#x2019;s going on?</a>
	</dt>
	<dd>
		<p>
			You need Perl 5.8.0 or later for Bricolage to properly handle non-ASCII characters. Also, The PostgreSQL database for Bricolage must use the UNICODE encoding. Please see <a href="http://www.bricolage.cc/docs/current/api/Bric::Admin">Bric::Admin</a> for further information on the recommended setup for letting Bricolage correctly handle non-ASCII content.
		</p>
	</dd>
	<dt>
		<a id="s4q12">Why do accented and other non-ASCII characters look right in Bricolage&#x2019;s internal preview, but not on my own preview server or my production server?</a>
	</dt>
	<dd>
		<p>
			You need to make sure that your non-Bricolage server or virtual host knows that it&#x2019;s serving content using the UTF-8 encoding. If you&#x2019;re running an Apache server, just add this to your <em>httpd.conf</em> and restart:
		</p>
<pre>AddDefaultCharset utf&#x002d;8</pre> 
		<p>
			Consult the documentation for your Web server for more information.
		</p>
	</dd>
	<dt>
		<a id="s4q13">The Bricolage SOAP server segfaults when I try to use it. What gives?</a>
	</dt>
	<dd>
		<p>
			Apache inadvertantly compiled the wrong expat XML parser into itself. Rebuild Apache, this time using the <code>&#x2014;disable-rule=EXPAT</code> option.
		</p>
	</dd>
</dl>
<h2>Miscellaneous</h2> 
<dl>
	<dt>
		<a id="s5q1">What does <q>Bricolage</q> mean?</a>
	</dt>
	<dd>
		<p>
			To quote the <q>About Bricolage</q> page when one clicks the Bricolage logo in the UI:
		</p>
		<blockquote>
			<p>
				The name <q>Bricolage</q> was not drawn directly from the common usage of the term in French, but rather from the first chapter of <q>The Savage Mind,</q> by the famed French anthropologist Claude L&eacute;vi-Strauss. In that famous discussion of scientific thought vs. mythical thought&#x2014;of science vs. <q>the science of the concrete</q>&#x2014;L&eacute;vi-Strauss declares, <q>Mythical thought is therefore a kind of intellectual <q>bricolage.</q></q>
			</p>
			<p>
				Bricolage is the product of a bricoleur, a kind of handyman who assembles the fruits of his labors from the tools he has at hand. Similarly, mythical thought uses the extant concepts available to the cultural bricoleur to shape the world of cultural understanding. In other words, one&#x2019;s understanding and interpretation of the world and its events derives from assembling new interpretations based on existing cultural (L&eacute;vi-Strauss would say <q>structural</q>) symbols. <q>Signs allow and even require the interposing and incorporation of a certain amount of human culture into reality,</q> L&eacute;vi-Strauss writes. Thus signs (or symbols, as modern anthropologists are more likely to call them) are the building blocks of cultural comprehension.
			</p>
			<p>
				Similarly, content is assembled in the Bricolage content management system by drawing on extant element types to create a new end product. Element type administrators function as L&eacute;vi-Straussian <q>scientists,</q> in that they create new symbols (element types) that document editors&#x2014;as new media bricoleurs&#x2014;draw upon to assemble and manage new structures of meaning (content).
			</p>
			<p>
				For those who may find this explanation too much a stretch, we fall back on the meaning of the term <q>bricolage</q> as it is commonly used in English, rather than French. For our French users, who might see the name and immediately think <q>big hack,</q> note that typical English definition, according to <cite>The American Heritage Dictionary of the English Language, Fourth Edition,</cite> is simply, <q>something made or put together using whatever materials happen to be available.</q> This definition nicely describes how Bricolage documents are built from the element types defined for them.
			</p>
			<p>
				<cite>David Wheeler</cite>
			</p>
		</blockquote>
	</dd>
	<dt>
		<a id="s5q2">Where can I get more information?</a>
	</dt>
	<dd>
		<p>
			Read the <em>README</em> document in the directory where you unpacked Bricolage to learn about other documents on specific things like Bricolage administration, usage, or hacking. The project&#x2019;s web site is <a href="http://www.bricolage.cc">http://www.bricolage.cc/</a>. The web site contains online documentation and information about mailing lists.
		</p>
	</dd>
	<dt>
		<a id="s5q3">I can&#x2019;t get my head around the idea of workflow. Is there any documentation on it?</a>
	</dt>
	<dd>
		<p>
			Not really, no. We&#x2019;ll likely write some one of these days. in the meantime, you might find some use in <a href="http://www.arachna.com/edu/talks/iswp/index.html">this presentation</a> given at the 2000 OSCON by Ian Kallen, in which he discussed what Salon needed out of a CMS (including workflow) and how he came to select the tools to use the CMS that was the proof-of-concept for Bricolage.
		</p>
	</dd>
	<dt>
		<a id="s5q4">Why do searches return only objects with fields that start with my query string, rather than containing the query string anywhere in the field?</a>
	</dt>
	<dd>
		<p>
			This behavior is intentional. The search interface goes directly into an SQL query, and thus supports SQL wild card characters. Unless you query for a string at the beginning of a column, any index on that column won&#x2019;t be used. So we default to only searching at the beginning of a field in order to take advantage of the speed provided by an index.
		</p>
		<p>
			However, you can get around this functionality in two ways. You can by put a <q>%</q> in front of your search string, thereby forcing the SQL query to be a full substring query. Or you can enable on the <code>FULL_SEARCH</code> <em>bricolage.conf</em> directive and restart Bricolage. But know that either of these methods will be a lot slower (though you probably won&#x2019;t notice much until you have tens of thousnds of documents).
		</p>
	</dd>
	<dt>
		<a id="s5q5">Why can&#x2019;t I see all the stories I should see in Find Stories/Find Media/Find Templates ?</a>
	</dt>
	<dd>
		<p>
			What is your <q>Filter search results by site context</q> preference set to? When this preference is set to <q>On</q>, Bricolage filters search results according to the Site context selected in the select list at the top right-hand corer of the Bricolage interface.
		</p>
	</dd>
	<dt>
		<a id="s5q6">Does Bricolage have a memory leak?</a>
	</dt>
	<dd>
		<p>
			No. Bricolage can use a lot of memory resources, especially if you publish a lot of documents at once, such as via the SOAP interface. Perl grabs the memory it needs, but it never releases it back to the operating system, although it will reuse it before asking the OS for more. So if you&#x2019;ve published a lot of stories at once or done anything else to cause Bricolage to load a lot of data (such as used the search interface to get a list of all 10,000 stories in your Bricolage database), then the process that handled your request will become quite large and stay that way for its lifetime.
		</p>
		<p>
			There are a number of ways to address this issue:
		</p>
		<div class="list">
			<ul>
				<li>
					<p>
						If you&#x2019;re using <code>bric_soap</code> to execute big SOAP requests, use its <code>&#x2014;chunks</code> option whenever possible to cut down on the amount of work any one request is doing.
					</p>
				</li>
				<li>
					<p>
						Change your Apache configuration to get a better handle on your process sizes. Set <code>MaxSpareServers</code> and <code>MinSpareServers</code> to a reasonable numbers, and set <code>MaxRequestsPerChild</code> to limit the number of requests any one child handles. See the <a href="http://httpd.apache.org/docs/">Apache documentation</a> for more information on these and related directives.
					</p>
				</li>
				<li>
					<p>
						Use Bricolage&#x2019;s support for Apache::SizeLimit. This support is enabled via the <code>CHECK_PROCESS_SIZE</code> <em>bricolage.conf</em> directive, and you can tune it using the <code>MAX_PROCESS_SIZE</code>, <code>CHECK_FREQUENCY</code>, <code>MIN_SHARE_SIZE</code>, and <code>MAX_UNSHARED_SIZE</code> directives, as well. See <a href="/docs/current/api/Bric::Admin">Bric::Admin</a> for details.
					</p>
				</li>
				<li>
					<p>
						If you are using any character sets besides UTF-8, specify these character sets with the <code>LOAD_CHAR_SETS</code> directive. This will make sure that the character sets you are using are pre-loaded during server startup. This is especially important for large character sets like Big5 or Shift-JIS.
					</p>
				</li>
				<li>
					<p>
						If you are using any languages besides <q>en_us</q>, specify these languages with the <code>LOAD_LANGUAGES</code> directive. This will make sure that the languages are pre-loaded during server startup. If you are using any time zones besides <q>UTC</q>, specify them the <code>LOAD_TIME_ZONES</code> directivE. This will make sure that the time zones are pre-loaded during server startup. 
					</p>
				</li>
			</ul>
		</div>
	</dd>
	<dt>
		<a id="s5q7">I accidentally deleted a category and now I can&#x2019;t create it again. How do I get my category back?</a>
	</dt>
	<dd>
		<p>
			As with stories, media, templates, element types, and most other objects in Bricolage, deleted categories don&#x2019;t actually get deleted but instead marked inactive in the database. This is so that any documents or templates that currently exist and use the deleted category will continue to work. A deleted (that is, deactivated) category can be brought back by updating the database directly:
		</p>
<pre>% psql &#x002d;U [username] [databasename]
databasename=&gt; SELECT id, site__id, asset_grp_id
databasename&#x002d;&gt; FROM   category
databasename&#x002d;&gt; WHERE  uri = &#39;[category_uri]&#39;;
 id   | site__id | asset_grp_id 
&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;+&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;+&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;&#x002d;
 1024       2222           3333
databasename&#x002d;&gt; 
databasename&#x002d;&gt; UPDATE category
databasename&#x002d;&gt; SET    active = 1
databasename&#x002d;&gt; WHERE  id = 1024;
UPDATE 1
databasename=&gt; 
databasename=&gt; UPDATE grp
databasename&#x002d;&gt; SET    active = 1
databasename&#x002d;&gt; WHERE  id = 3333;
UPDATE 1
databasename=% \q</pre> 
		<p>
			The arguments in brackets above are:
		</p>
		<div class="list">
			<ul>
				<li>
					<p>
						<strong>username</strong>: The username for your Bricolage PostgreSQL user. This is the username that Bricolage itself uses to connect to the PostgreSQL database, and which is listed as the <code>DBI_USER</code> <em>bricolage.conf</em> directive.
					</p>
				</li>
				<li>
					<p>
						<strong>databasename:</strong> The name of the Bricolage database. This is the database that Bricoalge itself uses, and which is listed as the <code>DB_NAME</code> <em>bricolage.conf</em> directive.
					</p>
				</li>
				<li>
					<p>
						<strong>category_uri:</strong> The URI of the category you wish to re-activate. We select the <code>site__id</code> column, as well, because there might be other sites with the same category URI. If there are, be sure to select the category ID from the correct site; check the contents of the <code>site</code> table for the appropriate site.
					</p>
				</li>
			</ul>
		</div>
	</dd>
	<dt>
		<a id="s5q8">What is the difference between URIs and and Fixed URIs? What is the relevance/standard use/importance of this feature in Bricolage 1.10?</a>
	</dt>
	<dd>
		<p>
			The distinction between fixed URIs and non-fixed URIs is the result of an historical need for the difference at Salon, but it turns out to be pretty useful in the general sense. Prior to Bricolage 1.4 the two formats were not configurable, but locked down. The fact that they became configurable and that output channels could include other output channels has made the distinction basically unnecessary, but it&#x2019;s still useful.
		</p>
		<p>
			Think of it this way: A non-fixed URI is for a story that is tied to a particular date. At Salon and other magazines, this usually means an article published with a particular cover date. For example, the latest cover story in <cite>Vibe</cite> has this URI:
		</p>
<pre>/news/cover_stories/2006/08/janet_jackson_forever_young/</pre> 
		<p>
			That&#x2019;s the original URI format, <code>/%{categories}/%Y/%m/%d/%{slug}/</code>, used in this case because the article was published on a specific (cover) date. This is a standard, meaningful URI: looking at it alone, you can be pretty sure what it contains.
		</p>
		<p>
			Another page has this URI:
		</p>
<pre>/news/cover_stories/</pre> 
		<p>
			Note that it has no date in its URI; it&#x2019;s the traditional (in Bricolage) Fixed URI format of <code>/%{categories}/</code>. We call it <q>Fixed</q> because it refers to a page that&#x2019;s always relevant and doesn&#x2019;t shift over time. <q>Fixed</q> perhaps insn&#x2019;t a great word for it; a better word might be <q>Cover</q>. But the idea is that a fixed URI is for stories that are an important part of the hierarchy of a site, usually called <q>Section Covers,</q> <q>Section Home Pages,</q> <q>Category Home Pages,</q> or something similar. The Home Page on any site is the same thing: A story with the Fixed URI <code>/</code>.
		</p>
		<p>
			Here&#x2019;s another example. There are usually two different types of images on the typical site: Those used for navigation, banners, headers, footers, and whatnot (not to mention CSS), and those specific to a particular story. The first is fixed, because you always want it to be in the same place, where you can find it, such as <em>/ui/img/banner.jpg</em>. The latter should be non-fixed, because it&#x2019;s specific to a particular date or story, such as <em>/music/news/2006/06/outkast/group_photo.jpg</em>.
		</p>
	</dd>
</dl>
