
import { useQuery } from "@tanstack/react-query";
import { createFileRoute } from "@tanstack/react-router";
import { Copy, Users, Share2 } from "lucide-react";
import { toast } from "sonner";
import { profileQuery, referralsQuery } from "@/lib/queries";
import { formatDate } from "@/lib/utils";
import { Button } from "@/components/ui/button";
import {
  Card,
  CardContent,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";

export const Route = createFileRoute("/_authenticated/referrals")({
  component: ReferralsPage,
});

function ReferralsPage() {
  const { data: profile } = useQuery(profileQuery);
  const { data: referrals = [] } = useQuery(referralsQuery);

  const referralCode = profile?.referral_code ?? "";
  const inviteLink = `${window.location.origin}/register?ref=${referralCode}`;

  async function copyText(value: string, label: string) {
    try {
      await navigator.clipboard.writeText(value);
      toast.success(`${label} copied`);
    } catch {
      toast.error("Could not copy. Please copy manually.");
    }
  }

  return (
    <main className="mx-auto w-full max-w-5xl space-y-6 p-4">
      <header>
        <h1 className="text-2xl font-bold">Referral Center</h1>
        <p className="text-muted-foreground">
          Invite people to explore the EV Invest community.
        </p>
      </header>

      <div className="grid gap-4 md:grid-cols-2">
        <Card>
          <CardHeader>
            <CardTitle className="flex items-center gap-2">
              <Share2 className="h-5 w-5" />
              Your referral code
            </CardTitle>
          </CardHeader>
          <CardContent className="space-y-3">
            <div className="break-all rounded-lg bg-muted p-3 font-mono">
              {referralCode || "Not available"}
            </div>
            <Button
              className="w-full"
              disabled={!referralCode}
              onClick={() => copyText(referralCode, "Referral code")}
            >
              <Copy className="mr-2 h-4 w-4" />
              Copy code
            </Button>
          </CardContent>
        </Card>

        <Card>
          <CardHeader>
            <CardTitle>Invitation link</CardTitle>
          </CardHeader>
          <CardContent className="space-y-3">
            <div className="break-all rounded-lg bg-muted p-3 text-sm">
              {inviteLink}
            </div>
            <Button
              className="w-full"
              disabled={!referralCode}
              onClick={() => copyText(inviteLink, "Invitation link")}
            >
              <Copy className="mr-2 h-4 w-4" />
              Copy invitation link
            </Button>
          </CardContent>
        </Card>
      </div>

      <Card>
        <CardHeader>
          <CardTitle className="flex items-center gap-2">
            <Users className="h-5 w-5" />
            Community members
          </CardTitle>
        </CardHeader>
        <CardContent>
          <p className="text-3xl font-bold">{referrals.length}</p>
          <p className="text-sm text-muted-foreground">
            People registered through your referral link
          </p>
        </CardContent>
      </Card>

      <Card>
        <CardHeader>
          <CardTitle>Referred members</CardTitle>
        </CardHeader>
        <CardContent>
          {referrals.length === 0 ? (
            <p className="py-6 text-center text-muted-foreground">
              No referred members yet.
            </p>
          ) : (
            <div className="space-y-3">
              {referrals.map((row) => (
                <div
                  key={row.id}
                  className="flex flex-wrap items-center justify-between gap-2 border-b pb-3"
                >
                  <div>
                    <p className="font-medium">
                      Member {String(row.id).slice(0, 8)}
                    </p>
                    <p className="text-xs text-muted-foreground">
                      Joined {formatDate(row.created_at)}
                    </p>
                  </div>
                  <span className="rounded-full bg-primary/10 px-3 py-1 text-xs font-semibold text-primary">
                    Registered
                  </span>
                </div>
              ))}
            </div>
          )}
        </CardContent>
      </Card>

      <p className="text-sm text-muted-foreground">
        Referral tracking is informational only. No recruitment commissions
        or guaranteed earnings are offered.
      </p>
    </main>
  );
}

