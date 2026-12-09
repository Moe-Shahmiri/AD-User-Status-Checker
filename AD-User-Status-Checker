Add-Type -AssemblyName System.Windows.Forms
Add-Type -AssemblyName System.Drawing

# --- Enterprise UI Theme Colors ---
$PrimaryNavy   = [System.Drawing.Color]::FromArgb(255, 28, 45, 75)
$AccentBlue    = [System.Drawing.Color]::FromArgb(255, 0, 115, 175)
$BackgroundGrey = [System.Drawing.Color]::FromArgb(255, 245, 245, 245)
$White         = [System.Drawing.Color]::White
$ErrorRed      = [System.Drawing.Color]::FromArgb(255, 180, 0, 0)
$SuccessGreen  = [System.Drawing.Color]::FromArgb(255, 0, 150, 0)
$InfoBlue      = [System.Drawing.Color]::FromArgb(255, 0, 102, 204)
$CopyGrey      = [System.Drawing.Color]::FromArgb(255, 100, 100, 100)

# --- Main Window ---
$Form = New-Object System.Windows.Forms.Form
$Form.Text = "AD Explorer"
$Form.Size = New-Object System.Drawing.Size(650, 900)
$Form.StartPosition = "CenterScreen"
$Form.BackColor = $BackgroundGrey
$Form.Font = New-Object System.Drawing.Font("Segoe UI", 10)
$Form.FormBorderStyle = "FixedDialog"
$Form.MaximizeBox = $false

# --- Header ---
$HeaderPanel = New-Object System.Windows.Forms.Panel
$HeaderPanel.Size = New-Object System.Drawing.Size(650, 85)
$HeaderPanel.BackColor = $PrimaryNavy
$HeaderPanel.Dock = "Top"

$TitleLabel = New-Object System.Windows.Forms.Label
$TitleLabel.Text = "AD USER ACCOUNT AUDIT"
$TitleLabel.ForeColor = $White
$TitleLabel.Font = New-Object System.Drawing.Font("Segoe UI Semibold", 18)
$TitleLabel.Size = New-Object System.Drawing.Size(650, 85)
$TitleLabel.TextAlign = "MiddleCenter"
$HeaderPanel.Controls.Add($TitleLabel)
$Form.Controls.Add($HeaderPanel)

# --- Input Section ---
$InputLabel = New-Object System.Windows.Forms.Label
$InputLabel.Text = "Enter Username:"
$InputLabel.Location = New-Object System.Drawing.Point(35, 110)
$InputLabel.AutoSize = $true
$Form.Controls.Add($InputLabel)

$TxtUsername = New-Object System.Windows.Forms.TextBox
$TxtUsername.Location = New-Object System.Drawing.Point(35, 135)
$TxtUsername.Size = New-Object System.Drawing.Size(250, 30)
$Form.Controls.Add($TxtUsername)

$BtnSearch = New-Object System.Windows.Forms.Button
$BtnSearch.Text = "START"
$BtnSearch.Location = New-Object System.Drawing.Point(300, 132)
$BtnSearch.Size = New-Object System.Drawing.Size(120, 38)
$BtnSearch.BackColor = $AccentBlue
$BtnSearch.ForeColor = $White
$BtnSearch.FlatStyle = "Popup"
$BtnSearch.Font = New-Object System.Drawing.Font("Segoe UI Bold", 10)
$Form.Controls.Add($BtnSearch)

# Enable pressing Enter key to search
$Form.AcceptButton = $BtnSearch

# --- Results Area (With ScrollBar) ---
$ResultBox = New-Object System.Windows.Forms.RichTextBox
$ResultBox.Location = New-Object System.Drawing.Point(35, 195)
$ResultBox.Size = New-Object System.Drawing.Size(565, 550)
$ResultBox.ReadOnly = $true
$ResultBox.BackColor = $White
$ResultBox.BorderStyle = "None"
$ResultBox.ScrollBars = "Vertical"
$ResultBox.Font = New-Object System.Drawing.Font("Consolas", 11)
$Form.Controls.Add($ResultBox)

# --- Copy Button ---
$BtnCopy = New-Object System.Windows.Forms.Button
$BtnCopy.Text = "COPY TO CLIPBOARD"
$BtnCopy.Location = New-Object System.Drawing.Point(35, 765)
$BtnCopy.Size = New-Object System.Drawing.Size(565, 40)
$BtnCopy.BackColor = $CopyGrey
$BtnCopy.ForeColor = $White
$BtnCopy.FlatStyle = "Popup"
$Form.Controls.Add($BtnCopy)

# --- Search Logic ---
$BtnSearch.Add_Click({
    $SearchName = $TxtUsername.Text.Trim()
    if ([string]::IsNullOrWhiteSpace($SearchName)) { return }

    $ResultBox.Clear()
    try {
        $User = Get-ADUser -Identity $SearchName -Properties DisplayName, Enabled, LockedOut, whenCreated, lastLogonDate, pwdLastSet, "msDS-UserPasswordExpiryTimeComputed", PasswordNeverExpires, badPwdCount, lastBadPasswordAttempt, logonCount, Department, Title, MemberOf -ErrorAction Stop

        if ($User) {
            $ResultBox.SelectionColor = $AccentBlue
            $ResultBox.SelectionFont = New-Object System.Drawing.Font("Consolas", 11, [System.Drawing.FontStyle]::Bold)
            $ResultBox.AppendText("--- USER PROFILE: $($User.DisplayName) ---`n`n")
            
            $ResultBox.SelectionColor = [System.Drawing.Color]::Black
            $ResultBox.SelectionFont = New-Object System.Drawing.Font("Consolas", 11)

            # Account & Lockout Status
            $ResultBox.AppendText("Account Status:    $(if($User.Enabled){'Enabled'}else{'Disabled'})`n")
            $ResultBox.AppendText("Lockout Status:    ")
            if ($User.LockedOut) { $ResultBox.SelectionColor = $ErrorRed; $ResultBox.AppendText("LOCKED`n") } 
            else { $ResultBox.SelectionColor = $SuccessGreen; $ResultBox.AppendText("NOT LOCKED`n") }
            
            $ResultBox.SelectionColor = [System.Drawing.Color]::Black

            # Password Expiry Logic Safe Check
            $ResultBox.AppendText("Password Status:   ")
            if ($User.PasswordNeverExpires) {
                $ResultBox.SelectionColor = $InfoBlue; $ResultBox.AppendText("NEVER EXPIRES`n")
            } else {
                $rawExpiry = $User."msDS-UserPasswordExpiryTimeComputed"
                if ($null -ne $rawExpiry -and $rawExpiry -gt 0 -and $rawExpiry -ne 9223372036854775807) {
                    $ExpiryTime = [datetime]::FromFileTime($rawExpiry)
                    if ($ExpiryTime -lt (Get-Date)) { $ResultBox.SelectionColor = $ErrorRed; $ResultBox.AppendText("EXPIRED (on $ExpiryTime)`n") }
                    else { $ResultBox.SelectionColor = $SuccessGreen; $ResultBox.AppendText("ACTIVE (Expires on $ExpiryTime)`n") }
                } else {
                    $ResultBox.SelectionColor = $InfoBlue; $ResultBox.AppendText("NEVER EXPIRES / N/A`n")
                }
            }
            
            $ResultBox.SelectionColor = [System.Drawing.Color]::Black
            $pwdLastSetDate = if($null -ne $User.pwdLastSet -and $User.pwdLastSet -gt 0){[datetime]::FromFileTime($User.pwdLastSet)}else{"Never Set"}
            $ResultBox.AppendText("Password Last Set: $pwdLastSetDate`n")
            
            $ResultBox.AppendText("--------------------------------------------------`n")
            $ResultBox.AppendText("Bad Pwd Count:     $($User.badPwdCount)`n")
            $ResultBox.AppendText("Last Bad Attempt:  $($User.lastBadPasswordAttempt)`n")
            $ResultBox.AppendText("Logon Count:       $($User.logonCount)`n")
            $ResultBox.AppendText("--------------------------------------------------`n")
            $ResultBox.AppendText("Created On:        $($User.whenCreated)`n")
            $ResultBox.AppendText("Last Success:      $($User.lastLogonDate)`n")
            $ResultBox.AppendText("Department:        $($User.Department)`n")
            $ResultBox.AppendText("Job Title:         $($User.Title)`n")
            $ResultBox.AppendText("--------------------------------------------------`n")
            
            $ResultBox.SelectionFont = New-Object System.Drawing.Font("Consolas", 11, [System.Drawing.FontStyle]::Bold)
            $ResultBox.AppendText("MEMBER OF GROUPS:`n")
            $ResultBox.SelectionFont = New-Object System.Drawing.Font("Consolas", 11)

            # Robust Group Name Parsing
            if ($User.MemberOf) {
                foreach ($groupDN in $User.MemberOf) {
                    if ($groupDN -match '^CN=(?<cn>.+?),(?:OU|CN|DC)=') {
                        $groupName = $Matches['cn']
                    } else {
                        $groupName = $groupDN
                    }
                    $ResultBox.AppendText(" • $groupName`n")
                }
            } else { $ResultBox.AppendText(" • No groups found.`n") }
            
            # Scroll back to top
            $ResultBox.SelectionStart = 0
            $ResultBox.ScrollToCaret()
        }
    }
    catch {
        $ResultBox.SelectionColor = $ErrorRed
        $ResultBox.AppendText("ERROR: $($_.Exception.Message)")
    }
})

# --- Copy Logic ---
$BtnCopy.Add_Click({
    if ($ResultBox.Text) { 
        [System.Windows.Forms.Clipboard]::SetText($ResultBox.Text)
        $BtnCopy.Text = "COPIED!"
        $BtnCopy.BackColor = $SuccessGreen
        $Form.Refresh()
        Start-Sleep -m 400
        $BtnCopy.Text = "COPY TO CLIPBOARD"
        $BtnCopy.BackColor = $CopyGrey
    }
})

$Form.ShowDialog()
