h2. Prerequisites

h3. Servers

This guide assumes the use of two Ubuntu 10.04 servers, both with the "ssh":http://packages.ubuntu.com/lucid/ssh package installed, which provides both the OpenSSH client and the OpenSSH server.  An SFTP server is included as part of the OpenSSH server.

One server is the Bricolage server -- the server on which Bricolage CMS is running.  The other server is a remote server onto which the Bricolage content is to be published.  The remote server hostname is shown as <code>remote_server</code>, and the user with permissions to the remote directory structure is <code>remote_user</code>.

h3. Dependencies

It is assumed that libgmp3-dev libssh2, Net::SFTP, Net::SSH2 and Net::SSH::Perl have all been installed on the Bricolage server.  See [[Installing Bricolage 2.0.1 on Ubuntu 10.04 LTS (Lucid Lynx)]] for more information.  Note that it is recommended that the latest version of libssh2 be installed from source, rather than using the Ubuntu libssh2-1-dev package.

h2. Create a user on the remote server

Create a separate user account for the website files on the remote server.  A <code>public_html</code> directory in the user's home area will be used as the website's document root.

<pre><code>sudo adduser \
  --system \
  --home /srv/www/website \
  --group \
  remote_user
</code></pre>

Create a password for the remote user:

<pre><code>sudo passwd remote_user
</code></pre>

h2. Create SSH certificates on the Bricolage server

Make directory for SSH certificates:

<pre><code>sudo mkdir -m 0700 /usr/local/bricolage/.ssh
</code></pre>

Create SSH certificates -- for added security, enter a password when prompted:

<pre><code>sudo ssh-keygen \
  -t rsa \
  -b 4096 \
  -C "Bricolage" \
  -f /usr/local/bricolage/.ssh/id_rsa
</code></pre>

Set the appropriate permissions:

<pre><code>sudo chown -R www-data:www-data /usr/local/bricolage/.ssh
sudo chmod 0600 \
  /usr/local/bricolage/.ssh/id_rsa \
  /usr/local/bricolage/.ssh/id_rsa.pub
</code></pre>

h2. Configure Bricolage to enable SFTP

For more information about the configuration directives, see "Distribution Configuration":http://bricolagecms.org/docs/current/api/Bric::Admin#Distribution-Configuration.

Edit <code>bricolage.conf</code>:

<pre><code>sudo vim /usr/local/bricolage/conf/bricolage.conf
</code></pre>

<pre><code>ENABLE_SFTP_MOVER       = Yes
SFTP_MOVER_CIPHER       = 0
SFTP_KEY_TYPE           = ssh-rsa
SFTP_PRIVATE_KEY_FILE   = /usr/local/bricolage/.ssh/id_rsa
SFTP_PUBLIC_KEY_FILE    = /usr/local/bricolage/.ssh/id_rsa.pub
FTP_UNLINK_BEFORE_MOVE  = Yes
</code></pre>

*Note:* Enabling <code>FTP_UNLINK_BEFORE_MOVE</code> is optional.  However, if you receive the following error when attempting to publish, enabling it should solve the problem:

<pre><code>An error occurred while processing your request:

Error renaming 'index.htm.tmp' to 'index.htm' on 'my_server'

4 SSH_FX_FAILURE
</code></pre>

Restart Bricolage:

<pre><code>sudo /etc/init.d/bric_apachectl restart
</code></pre>

Copy the public key to remote server:

<pre><code>sudo ssh-copy-id -i /usr/local/bricolage/.ssh/id_rsa remote_user@my_server
</code></pre>

Check that you can login via SFTP:

<pre><code>sudo sftp -oIdentityFile=/usr/local/bricolage/.ssh/id_rsa remote_user@my_server
</code></pre>

If you are unable to connect, ensure that the file permissions for the SSH keys are correct, and that you are using the correct username and password.

Type <code>quit</code> to exit the SFTP console.

hDisable SSH password authentication on remote server (optional):

<pre><code>sudo vim /etc/ssh/sshd_config
</code></pre>

<pre><code># Change to no to disable tunnelled clear text passwords
#PasswordAuthentication yes
PasswordAuthentication no
</code></pre>

Restart the SSH daemon:

<pre><code>sudo /etc/init.d/ssh restart
</code></pre>

h2. Configure Bricolage

From the Bricolage GUI:

__Distribution &rarr; Destinations &rarr; Add a New Destination__

|_. Name             |_. Move Method |_. Copy Resources |_. Publishes |_. Previews |
|   My Remote Server |   SFTP        |   No             |   Yes       |   No       |


In section 2, OUTPUT CHANNELS, add the required Output Channels.

__Next &rarr;__

Add a New Action (section 4, ACTIONS)

|_. Type |
|   Move |

__Next &rarr;__

Add A New Server (section 5, SERVERS)

|_. Host Name     |_. OS   |_. Document Root                |_. Login       |_. Password             |
|   remote_server |_. Unix |_. /srv/www/website/public_html |   remote_user |_. __SSH key password__ |
